
## Project details
The website gets its data from two sources -
1. The api open-sourced by the [Covid19 India](https://github.com/covid19india/api) team. <br />
Barring the Piechart, all other components pull data from various end-points exposed by the API.

2. \** **This feature has been excluded temporarily** \**. The [Covid19 dashboard](https://covid19.karnataka.gov.in/covid-dashboard/dashboard.html) maintained by the government of Karnataka<br />
The pie chart pulls gender information indirectly from this dashboard. A Python program scrapes the gender statistics from the dashboard and exposes this data via the [https://kar.covid19-info.website/gender.json](https://kar.covid19-info.website/gender.json) endpoint. Refer to the [covid19-kar-api](https://github.com/AbhishekPednekar84/covid19-kar-api) repository for more details.



