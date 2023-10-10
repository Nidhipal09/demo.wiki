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

<tr>
<td rowspan="4">

**UpdateAttribute**
</td>
<td>Updates the attributes of a FlowFile with user-defined properties.</td>
<td>

[UpdateAttribute Documentation](https://nifi.apache.org/docs/nifi-docs/components/org.apache.nifi/nifi-standard-nar/1.23.2/org.apache.nifi.processors.standard.UpdateAttribute/index.html)
</td>
<td>

</td>
<td>Attribute Name 1</td>
<td>The name of the first attribute to update.</td>
<td>Specify the desired value for this attribute.</td>
</tr>
<tr>
<td>

</td>
<td>

</td>
<td>

</td>
<td>Attribute Name 2</td>
<td>The name of the second attribute to update.</td>
<td>Specify the desired value for this attribute.</td>
</tr>
<tr>
<td>

</td>
<td>

</td>
<td>

</td>

</tr>
<tr>
<td rowspan="4">

**ListSftp**
</td>
<td>Lists files and directories from an SFTP server.</td>
<td>

[ListSftp Documentation](https://nifi.apache.org/docs/nifi-docs/components/org.apache.nifi/nifi-standard-nar/1.23.2/org.apache.nifi.processors.standard.ListSftp/index.html)
</td>
<td>

</td>
<td>SFTP Hostname</td>
<td>The hostname or IP address of the SFTP server.</td>
<td>Specify the SFTP server's hostname or IP address.</td>
</tr>
<tr>
<td>

</td>
<td>

</td>
<td>

</td>
<td>SFTP Port</td>
<td>The port number for the SFTP server (default is 22).</td>
<td>Specify the SFTP server's port number if it's different from the default.</td>
</tr>
<tr>
<td>

</td>
<td>

</td>
<td>

</td>
<td>SFTP Username</td>
<td>The username for authenticating to the SFTP server.</td>
<td>Specify the SFTP username for authentication.</td>
</tr>
<tr>
<td>

</td>
<td>

</td>
<td>

</td>
<td>SFTP Password</td>
<td>The password for authenticating to the SFTP server.</td>
<td>Specify the SFTP password for authentication.</td>
</tr>
</table>

</table>

