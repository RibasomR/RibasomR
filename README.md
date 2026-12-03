# Vladislav Velikanov

**Senior Python Backend Engineer** · Django, FastAPI, PostgreSQL

I build payment integrations, APIs and background jobs that recover from timeouts and duplicate requests.

## See the code run

### One job, one charge

The PostgreSQL demo reserves one credit, saves the result, and replays it on a second request. The final balance shows exactly one credit consumed.

[![Demo output showing one reserved credit, a saved result, a replay and one consumed credit](https://raw.githubusercontent.com/RibasomR/python-job-retries/main/assets/demo-output.png)](https://github.com/RibasomR/python-job-retries#start-with-docker)

[Run with Docker](https://github.com/RibasomR/python-job-retries#start-with-docker) · [Run the lost-response scenario in Prefect](https://github.com/RibasomR/python-job-retries/tree/main/examples/prefect-retries)

### One report, separate currency totals

The reporting exercise uses Finance Bot's SQLAlchemy query with synthetic records. The output shows separate totals for Alice and Bob and how a date filter changes Alice's totals.

[![Reporting output showing independent user totals, separate currency totals and a date-filtered result](https://raw.githubusercontent.com/RibasomR/finance-bot/main/examples/reporting-exercise/output.png)](https://github.com/RibasomR/finance-bot/tree/main/examples/reporting-exercise)

## Selected work

- **LeadHunter** · reduced one uncompressed API response from **14.3 MB to 359 kB** and kept all **87 revisions** accessible.
- **EchoNote** · rolled out credit balances to **415 accounts** and made retried jobs reuse their reservation.
- **Client payments** · built a Django tool to reconcile payments after a missing webhook.

[Engineering note on retries](articles/retrying-a-python-job-without-charging-twice.md) · [UCP booking discussion](https://github.com/Universal-Commerce-Protocol/ucp/discussions/1022#discussioncomment-20033253)

**Training** · [AWS Serverless badge](https://www.credly.com/badges/6cff9241-f060-4861-9aea-1ac4b6c9a3d7/public_url) · [Harvard CS50 SQL](https://cs50.harvard.edu/certificates/f23c31cb-7f09-4313-9943-038db7acfdc0)

[Email](mailto:velikanov.dev.work@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vladislav-velikanov/)
