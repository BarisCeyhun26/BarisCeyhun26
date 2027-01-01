<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Barış Ceyhun. Data engineering and open source.">
</picture>

I build data pipelines and fix bugs in open-source data tools. The animation shows what my [mobility-analytics-warehouse](https://github.com/BarisCeyhun26/mobility-analytics-warehouse) project does: every record goes through a quality check, valid ones are loaded into tables and bad ones are set aside.

I study computer engineering at Karabük University.

<table>
<tr>
<td width="420" valign="top"><b>Projects</b><br>A taxi data warehouse, a repository analyzer and a research tool.<br><a href="#projects">See the projects</a></td>
<td width="420" valign="top"><b>Open source</b><br>Fixes for dbt, Spark, Airflow and SQL tools.<br><a href="#open-source">See the pull requests</a></td>
</tr>
</table>

## Projects

- **[mobility-analytics-warehouse](https://github.com/BarisCeyhun26/mobility-analytics-warehouse)** loads 7 million NYC taxi trips into DuckDB. Each month is loaded exactly once, and the results are exported as CSV.
- **[repo-analyzer-lite](https://github.com/BarisCeyhun26/repo-analyzer-lite)** summarizes a local repository as JSON without opening or changing its files.
- **[Research-bot](https://github.com/BarisCeyhun26/Research-bot)** searches the web for a question, writes a summary with a language model and stores it in PostgreSQL. It has a Go backend and a Next.js frontend.
- **[data-communication-project](https://github.com/BarisCeyhun26/data-communication-project)** sends messages over sockets, corrupts them on the way and shows whether parity, CRC, Hamming code or a checksum catches the error.

## Open source

| Project | Change | Status |
| --- | --- | --- |
| [dbt-plan](https://github.com/PresentJay/dbt-plan) | Isolate the dbt tests from local settings ([#424](https://github.com/PresentJay/dbt-plan/pull/424))<br>Test SQL column extraction with rewritten queries ([#427](https://github.com/PresentJay/dbt-plan/pull/427)) | Merged |
| [dbt-metabase](https://github.com/gouline/dbt-metabase) | Find every table in comma-separated `FROM` lists ([#428](https://github.com/gouline/dbt-metabase/pull/428)) | Merged |
| [fastavro](https://github.com/fastavro/fastavro) | Accept the same `float` and `double` defaults in both schema forms ([#976](https://github.com/fastavro/fastavro/pull/976)) | Merged |
| [paracelsus](https://github.com/tedivm/paracelsus) | Keep Mermaid diagrams valid when comments contain quotes ([#70](https://github.com/tedivm/paracelsus/pull/70)) | Merged |
| [dbterd](https://github.com/datnguye/dbterd) | Select exposures with uppercase letters in their names ([#191](https://github.com/datnguye/dbterd/pull/191)) | Merged |
| [Dex](https://github.com/exmergo/dex) | Estimate monthly Dagster+ credits ([#2106](https://github.com/exmergo/dex/pull/2106)) | Merged |
| [Dex](https://github.com/exmergo/dex) | Render schedules as Airflow DAGs with Cosmos ([#2107](https://github.com/exmergo/dex/pull/2107)) | In review |
| [chispa](https://github.com/MrPowers/chispa) | Match rows with close nested floats in any row order ([#213](https://github.com/MrPowers/chispa/pull/213)) | In review |
| [sparkdantic](https://github.com/mitchelllisle/sparkdantic) | Keep decimal precision in nested types ([#909](https://github.com/mitchelllisle/sparkdantic/pull/909)) | In review |
| [SQLLineage](https://github.com/reata/sqllineage) | Find the right source columns in `MERGE` ([#927](https://github.com/reata/sqllineage/pull/927)) | In review |
| [Quix Streams](https://github.com/quixio/quix-streams) | Recover after a failed Pub/Sub publish ([#1261](https://github.com/quixio/quix-streams/pull/1261)) | In review |
| [dbt-checkpoint](https://github.com/dbt-checkpoint/dbt-checkpoint) | Write the model name in `ref()`, not its alias ([#395](https://github.com/dbt-checkpoint/dbt-checkpoint/pull/395)) | In review |
| [dbt-score](https://github.com/PicnicSupermarket/dbt-score) | Use the `show` option from the config file ([#257](https://github.com/PicnicSupermarket/dbt-score/pull/257)) | In review |

[All my public pull requests](https://github.com/search?q=author%3ABarisCeyhun26+type%3Apr+is%3Apublic+-user%3ABarisCeyhun26&type=pullrequests)

## Technologies and interests

Python, SQL, DuckDB, PostgreSQL, dbt, Airflow, Spark, Kafka, Java, Go, TypeScript, React, Next.js and Docker.

## Contact

[LinkedIn](https://www.linkedin.com/in/barisceyhun), [website](https://barisceyhun26.github.io/portfolio-site/) or [email](mailto:barisceyhunn1@outlook.com)

<details>
<summary><b>Türkçe</b></summary>
<br>

Veri hatları geliştiriyorum ve açık kaynak veri araçlarındaki hataları düzeltiyorum. Karabük Üniversitesi'nde bilgisayar mühendisliği okuyorum.

Yukarıdaki animasyon mobility-analytics-warehouse projemi anlatıyor: her kayıt kalite kontrolünden geçiyor, geçerli olanlar tablolara yükleniyor, hatalı olanlar ayrılıyor.

Bana [LinkedIn](https://www.linkedin.com/in/barisceyhun) veya [e-posta](mailto:barisceyhunn1@outlook.com) ile ulaşabilirsiniz.

</details>
