# Elastic (ELK) Stack

## Using Kibana

The Common Services team should take the following steps to set up another team with Kibana. As an example to explain the process, these instructions are written for a &#39;Parking Enforcement&#39; team.

1. **Know the format of the team&#39;s indices:**
   * The Client&#39;s log data is stored in Elasticsearch in indices whose name matches a format defined in the Logstash deployment configuration like this:<br />
   %{[@metadata][index]}-%{[@metadata][loglevel]}-%{+YYYY.MM.dd}<br />
   For example: &#39;parking\_service\_client-error-2020.01.29&#39;.

2. **Authorization** can be achieved with the &#39;enterprise&#39; security features and platform level configuration. For example: using OIDC integration and file-based rules.
A team should only have access to data in Elasticsearch that relates to their line of business. This isn&#39;t available &#39;out of the box&#39;. For now, we could use this (inferior) index-based approach:
    * In Kibana > management > index patterns, Create an Index Pattern named:
&#39;parking\_service\_client-\*&#39;
    * on Roles page, &#39;Create Role&#39;. Give the role name something like &#39;client\_parking\_1&#39;. Under the section &#39;Index Privileges add the allowed indices. For example: &#39;parking\_service\_client-\*&#39; with privilege: &#39;manage&#39;
    * on Users page, &#39;Create User&#39;. For example: &#39;John&#39; and add the role &#39;client\_parking\_1&#39;

    Notes:
    * Access to Kibana features can also be configured using Roles and Spaces. For example: a &#39;Marketing&#39; role could be given read-only access for creating visualizations.
    * the Kibana visualisations are shown on a dashboard made public through a reverse proxy server. There should be a way to set this up via the CLOGS API.
    * Currently the public dashboard can be edited because it is access via the root Kibana user account. We can use a dedicated Kibana user account for sharing dashboards that has &#39;kibana\_dashboard\_only\_user&#39; role to hide edit and create controls.

3. **Searching and querying** documents (records) is done on the Discover Page.
    * At the top of the left-hand column of search filters, make sure the Team&#39;s index pattern is applied (parking\_service\_client-\*)
    * Only the popular or recently used fields are listed under &#39;Available fields&#39;. Using the &#39;filter by type&#39; input, filter by &#39;clogs.&#39; to only list fields populated by the CLOGS API.
    * Logs should be filtered by &#39;clogs.type&#39;: PARKING\_SERVICE\_CLIENT
    * Save your search by clicking on &#39;Save&#39; above the top search bar. Choose a name that you will recognise. For example, &#39;Error Logs – search 1&#39;

    Notes:
    * The queries on the data can be applied as filters or typed KQL / Lucene. For example: 'clogs.data.response.status.keyword:201'
    * Make sure you set the desired time period in top right input.

4. **To create a visualization** , click on &#39;Visualize&#39;
Note: This will bring up the last updated Visualization. If you click on it again it brings up a list of all the saved Visualizations.
    * Click on &#39;Create visualization&#39;
    * Choose your type. For example: &#39;Pie&#39;
    * Choose the data source. For example, &#39;Error Logs – search 1&#39;.
You are now able to create visualizations form your CLOGS data.
    * For this example, I will divide the pie chart into segments representing different http responses.
      * Under Buckets select &#39;Split slices&#39;
      * Aggregate by &#39;Terms&#39;
      * Select data field &#39;clogs.data.response.status.keyword&#39;
    * Remember to save this visualization by clicking on the link in the top menu.

    Notes:
    * It was necessary to update the mappings cache in management > index patterns to ensure all our custom fields were available in the visualizations UI
    * Refresh / the visualization panel by clicking on the blue arrow.
    * Data from you index can be reformatted by editing the index mapping or the way the field is formatted. See: management > index patterns > the field > formatters

5. **You can then add this visualization to a dashboard**.
    * In the Dashboards page, click &#39;Add&#39; in top menu and choose your visualizations
    * You can then click the cog on each visualization to customize it further
    * Once you&#39;ve finished editing the dashboard click &#39;Save&#39; and &#39;share&#39; to get Iframe code

6. **Backup** your searches, queries, visualizations and settings.
    * In management > saved objects you can export these objects and re-import them anytime. The backup file is in JSON format
