---
title: "Building Enterprise Analytics in 2026: Why We Skipped the Query Builder"
date: 2026-11-30
description: "How we built enterprise analytics at telli with SQL, ClickHouse, row-level access control, and Charlie instead of a visual query builder."
tags:
  - "Enterprise analytics"
  - "Product development"
  - "AI agents"
---

When we started building analytics at [telli](https://www.telli.com/), some enterprise customers already had the reports they wanted. They had their own Excel files, their own definitions of success, and particular charts they used to report to management. We were sending them CSVs so they could get our data into that setup.

That worked, but it left quite a bit of work with the customer and with our forward-deployed engineers, or FDEs. Someone still had to prepare the data, import it, and build the visualizations. A slightly different question could mean doing parts of that again.

We wanted to give customers enough flexibility to report on whatever data they had available in telli. The obvious next step seemed to be a configurable dashboard with a query builder. We spent some time thinking about what that would involve, including whether we needed our own domain-specific language.

Then we got stuck on a more basic question: who would actually want to sit there configuring the query by hand if they could ask an agent to write it?

## Why build another way to write SQL?

The flexibility we wanted led us to SQL. Customers should be able to combine call data, contact properties, and outcomes in ways we hadn't thought of when building the feature.

A query builder that exposes enough of SQL to support that is a fairly complicated product. Selecting a table and adding a filter is the easy part. Once you get into joins, calculated values, grouping, and conditions on aggregated results, you need to make a lot of decisions about what the interface can express. You also need users to understand how those controls relate to their question.

A smaller language might simplify that interface, but we would have to design it, maintain it, and keep extending it when a customer needed something it couldn't express.

Meanwhile, Charlie, our product's AI assistant, could write SQL. That made it difficult to justify building an elaborate interface for constructing the same queries. We decided to use SQL and give Charlie the tools to query the data and configure the dashboard.

For example, a user could ask for appointment bookings by customer group, then ask to see the conversion rate instead of the absolute number. The follow-up changes the calculation and possibly the presentation. They can describe that change without working through a series of configuration panels.

This was a practical decision about the feature we were building. We wanted to spend our time making more reporting requests possible, and a query builder looked like a lot of work for an interaction we expected people to skip.

{{< figure src="/images/enterprise-analytics-create-dashboard.webp" alt="telli's New Dashboard dialog offering a blank dashboard, a template, or Build with Charlie" caption="Customers can start with a template or tell Charlie what they want to measure. Screenshot from telli's analytics launch." class="blog-post-figure" >}}

## Why we chose ClickHouse

Choosing SQL was only half the database decision. We also needed to decide where those queries should run.

We picked ClickHouse for analytical query performance and the ability to report on data only a couple of minutes behind the application. Query speed and data freshness were separate requirements: the charts needed to load quickly, and the numbers needed to reflect recent activity. A couple of minutes of reporting delay was acceptable for this feature.

The reporting workload is a good fit for a [column-oriented database](https://clickhouse.com/docs/intro). A chart might scan months of calls, read a few columns, and aggregate the results by agent, day, or outcome. Separating that workload also gives us room to tune analytics without making every reporting decision a decision about the application database.

PostgreSQL remains our application database. We copy selected tables into ClickHouse through [ClickPipes](https://clickhouse.com/docs/integrations/clickpipes/postgres), using change data capture to carry inserts, updates, and deletes into the analytics store. Dashboard and chart definitions stay in PostgreSQL; their data queries run against ClickHouse.

There is a cost to that separation. A record written in PostgreSQL doesn't appear in a dashboard in the same transaction. The replication pipeline can fall behind, and we have another database to operate. We need to distinguish a genuinely empty result from data that hasn't arrived yet.

Updates need attention too. The replicated tables use `ReplacingMergeTree` with a version column. Updated rows can coexist with older versions until ClickHouse merges them. For current-state reads, `FINAL` resolves those versions at query time; queries also need to handle the replication deletion marker. Otherwise a chart can double-count a call or include a record removed from the source. We include these rules in Charlie's SQL guidance.

We also build derived tables for expensive query patterns. One example stores call fields and extracted outcome values together, populated by a materialized view. That avoids repeatedly joining calls to expanded outcome rows when the question can be answered from one row per call. The derived table needs a historical backfill as well as a path for new data, and charts only benefit when their SQL actually uses it.

ClickHouse gave us a suitable place to run these queries. We still had to understand the queries people were asking it to run.

## We kept control over the charts

We made a different choice for visualization. Charlie has a catalog of chart types and can configure them to show the results of a query. He can't generate an arbitrary visualization inside the dashboard.

The catalog is broad enough to cover a lot of ground. A sales team might need a conversion funnel. A service team might want a Sankey showing why people called and how those calls ended. A manager might just want a few numbers and a trend.

We wanted those charts to look good and be understandable. Keeping the components under our control lets us work on labels, spacing, colors, and interaction once, then reuse that work across dashboards. It also makes the result feel like part of the product when several people create different reports.

{{< figure src="/images/enterprise-analytics-report-overview.webp" alt="telli HTML report with call metrics, an area chart for call volume, and a bar chart for call outcomes" caption="The real HTML report component, rendered locally with synthetic example data. The same chart components can serve different reporting needs." class="blog-post-figure" >}}

I could see us going further here. With a good visualization SDK and some design constraints, Charlie could have more freedom to build a custom presentation. That could be useful when the catalog becomes a real limitation. For this version, we preferred a consistent set of charts we could refine ourselves.

There is still a normal dashboard interface around all of this. Once someone has a report, they want to read it, change a date range, or apply a filter. Those are often quicker with a control than with another prompt. The agent is most useful when creating something or making a change that would otherwise require several configuration steps.

## SQL doesn't settle the meaning of the numbers

The part that still needs attention is whether a query answers the question the user meant to ask.

Take conversion rate. Are we counting calls or distinct contacts? A contact might receive several call attempts before booking. Do we include everyone we tried to reach, only people who answered, or only qualified contacts? Each version can be a reasonable metric, but they tell different stories.

The agent needs context about the data model and those definitions. Being able to produce valid SQL doesn't resolve an ambiguous business question. We still have to make the relationships understandable and help the user establish what a metric means.

There is a technical contract between the query and the visualization as well. The SQL returns columns; the chart configuration maps those columns to categories, values, axes, or Sankey edges. We validate the result and those bindings before rendering. That lets Charlie change the query and presentation together while keeping the renderer predictable.

## Row-level access belongs in the database

Giving an agent SQL access makes tenant isolation a concrete part of the design. A missing account filter must never turn a customer's chart into a query across everyone's data.

Our backend resolves the account from authenticated access and runs the query with that account's read-only ClickHouse credentials. [Row policies](https://clickhouse.com/docs/sql-reference/statements/create/row-policy) restrict the rows that identity can read from the permitted tables. A simplified example, using a dummy account, looks like this:

```sql
CREATE ROW POLICY demo_account_calls
ON analytics.calls
FOR SELECT USING
    account_id = toUUID('00000000-0000-0000-0000-000000000001')
TO demo_account_reader;
```

This illustrates one table's policy, rather than a complete access setup. The reader also needs read-only privileges, and every table exposed to customer queries needs the appropriate policy and grants. That includes derived tables added later for performance.

With that boundary in place, omitting `WHERE account_id = ...` from the generated SQL doesn't broaden the rows the reader can access. We don't depend on Charlie remembering the filter. The backend supplies credentials for each request, even when requests share a connection pool, and rejects missing or mismatched account credentials.

We bind runtime values such as date ranges, timezone, and the selected agent as query parameters. They let a saved chart respond to dashboard controls. The database identity and row policies provide the account boundary independently of those parameters.

Read-only access still allows expensive queries. We enforce execution-time and result-size limits, and validate the returned table before passing it to the chart renderer. A query returning one number can still scan a lot of data, so monitoring query duration, failures, and memory use remains part of operating the feature.

## Back to the customer's weekly report

The old spreadsheet workflow is a useful way to judge whether this approach helps.

If a customer already knows which numbers and visualizations they need, we can use that as the brief for a dashboard. They can adjust it with Charlie and create different views for the person running the operation, their manager, and other stakeholders.

The result can also leave the product. We support an interactive HTML export that can be shared through Slack, for example as a weekly update. Recipients open the file in their browser and explore the charts. It contains the data saved at export time, so everyone is looking at the same snapshot.

{{< figure src="/images/enterprise-analytics-report-flow.webp" alt="A Sankey chart in a telli HTML export showing synthetic calls flowing from dialed to connected, voicemail, or not reached, and then appointment outcomes" caption="A saved report keeps the charts interactive. This example uses synthetic data and shows the path from a call attempt to an appointment." class="blog-post-figure" >}}

That removes a lot of the repeated export-and-rebuild work. It also means the person receiving the report doesn't need to know how it was created or have the original conversation with Charlie.

## Faster for customers and FDEs

Customers can now do more of this work themselves. They can create a chart, ask for a different breakdown, and adapt a dashboard for another stakeholder.

When an FDE does the work, they are much faster too. They use the same agent to write queries and configure the report. Their understanding of the customer's operation is still valuable; they spend less time manually turning that understanding into charts.

That second benefit is easy to overlook if you only measure whether a feature is self-service. Even a reporting request that still needs our help takes much less work than before.

I would make the same decision again. SQL gave us the flexibility we needed, and Charlie gave people a usable way to work with it. We kept the chart design and the familiar controls for reading a dashboard. The large query-building interface we had considered never became necessary.
