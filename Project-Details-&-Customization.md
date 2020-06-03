
## Project details
The website gets its data from two sources -
1. The api open-sourced by the [Covid19 India](https://github.com/covid19india/api) team. <br />
Barring the Piechart, all other components pull data from various end-points exposed by the API.

2. The [Covid19 dashboard](https://covid19.karnataka.gov.in/covid-dashboard/dashboard.html) maintained by the government of Karnataka<br />
The pie chart pulls gender information indirectly from this dashboard. A Python program scrapes the gender statistics from the dashboard and exposes this data via the [https://kar.covid19-info.website/gender.json](https://kar.covid19-info.website/gender.json) endpoint.

---

## State-based customization
The website can easily be customized to pull data for any Indian state. However, at present, this is possible only for the components sourcing data from the [Covid19 India](https://github.com/covid19india/api) api. The pie chart is not directly customizable.

1. In the `config.js` file located in `src`, change the `STATE` and `STATE_CODE` constants to a state name (Ex: Kerala) and its corresponding state code (Ex: kl) respectively. This step alone will change the title, cards, table, bar charts and line chart. Note that the dimensions/scale of the charts might need to be tweaked especially if the customization is being done for states with a large number of cases.
2. To remove the pie chart from the site, delete the references to the `Piechart` component from `src/Charts.jsx`




