###Properties
| Name | Type        | Default scale | Optional (default value) |
| -----| ------------| --------------| -------------------------|
| x    | quantitative| linear        | no                       |
| y    | quantitative| linear        | no                       |
| size | quantitative| linear        | 10                       |
| color| categorical | color10       | 1                        |

###Examples
<table>
<tr>
<th>Mapping</th>
<th>Data sample</th>
</tr>
<tr>
<td>
No mapping
</td>
<td>
<pre><code>
{
    x: 1,
    y: 2,
    color: 0,
    size: 5
}
</code></pre>
or even
<pre><code>
{
    x: 1,
    y: 2
}
</code></pre>
</td>
</tr>
<tr>
<td>
<pre><code>
{
    x: 'effort',
    y: 'cycleTime',
    color: 'priority',
    size: 'bugsCount'
}
</code></pre>
</td>
<td>
<pre><code>
{
    effort: 1,
    cycleTime: 2.5,
    priority: 'High',
    bugsCount: 2
}
</code></pre>
</td>
</tr>
<tr>
<td>
<pre><code>
{
    x: tau.data.map('year').time(),
    y: tau.data.map('percentage').caption('HIV %').linear(),
    color: tau.data.map('country').color10()
}
</pre></code>
</td>
<td>
<pre><code>
{
    year: new Date('21-Jan-2013'),
    percentage: 0.3
    country: 'Belarus'
}
</pre></code>
</td>
</tr>
</table>