Details for NiFi Processors[ :](https://nifi.apache.org/docs/nifi-docs/components/org.apache.nifi/nifi-standard-nar/1.23.2/org.apache.nifi.processors.standard.Notify/index.html)

<table>
<tr>
<th>Processor Name</th>
<th>Description</th>
<th>Official Documentation</th>
<th>Example Scenarios</th>
<th>Property Name</th>
<th>Property Description</th>
<th>Comments</th>
</tr>
<tr>
<td rowspan="4">

**ExecuteSQLRecord**
</td>
<td>Executes provided SQL select query.</td>
<td>

[Execute SQL Record Document](https://nifi.apache.org/docs/nifi-docs/components/org.apache.nifi/nifi-standard-nar/1.5.0/org.apache.nifi.processors.standard.ExecuteSQL/index.html)
</td>
<td>

* Approve Order Flow ADOC
* Reset inventory file ADOC.
* POS cash sale ADOC
* Order To Invoice Flow ADOC.
</td>
<td>Database Connection Pooling Service</td>
<td>Here we write name of controller service which will establish DB connection for us.</td>
<td>e.g. DBCPConnectionPool, in this controller service will specify the DB details.</td>
</tr>
<tr>
<td>

</td>
<td>

</td>
<td>

</td>
<td>SQL select query</td>
<td>

Add SQL select query here. e.g.

SELECT order_id FROM order_header;
</td>
<td>

</td>
</tr>
<tr>
<td>

</td>
<td>

</td>
<td>

</td>

</tr>
</table>

