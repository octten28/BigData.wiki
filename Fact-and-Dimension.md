<html><head></head><body><p><strong>A fact table stores measurable, quantitative data, while a dimension table provides descriptive context for that data.</strong></p>
<p>Here’s a breakdown of each:</p>
<hr>
<h3>Fact Table</h3>
<ul>
<li><strong>Purpose</strong>: Stores <em>metrics</em> or <em>facts</em> about a business process.</li>
<li><strong>Content</strong>:
<ul>
<li><em>Numeric values</em> like sales amount, quantity sold, profit, etc.</li>
<li><em>Foreign keys</em> referencing related dimension tables.</li>
</ul></li>
<li><strong>Examples</strong>:
<ul>
<li>Sales amount per transaction</li>
<li>Number of items sold</li>
<li>Revenue per region</li>
</ul></li>
<li><strong>Characteristics</strong>:
<ul>
<li>Contains fewer attributes than dimension tables.</li>
<li>Grows rapidly as new transactions are recorded.</li>
<li>Often used for aggregation and analysis.</li>
</ul></li>
</ul>
<hr>
<h3>Dimension Table</h3>
<ul>
<li><strong>Purpose</strong>: Provides <em>contextual information</em> for facts.</li>
<li><strong>Content</strong>:
<ul>
<li><em>Descriptive attributes</em> like product name, customer location, date, etc.</li>
<li><em>Primary keys</em> that link to fact tables.</li>
</ul></li>
<li><strong>Examples</strong>:
<ul>
<li>Product details (name, category, brand)</li>
<li>Customer demographics (age, region, gender)</li>
<li>Time (day, month, year, quarter)</li>
</ul></li>
<li><strong>Characteristics</strong>:
<ul>
<li>Rich in attributes for filtering and grouping.</li>
<li>Typically smaller and more stable than fact tables.</li>
</ul></li>
</ul>
<hr>
<h3> Schema Relationship</h3>
<ul>
<li>In a <strong>star schema</strong>, the fact table is at the center, surrounded by dimension tables.</li>
<li>In a <strong>snowflake schema</strong>, dimension tables may be normalized into sub-dimensions.</li>
</ul>
<hr>
<h3>Summary Comparison</h3>

Feature | Fact Table | Dimension Table
-- | -- | --
Data Type | Quantitative (measurable) | Qualitative (descriptive)
Purpose | Stores metrics | Provides context
Keys | Foreign keys to dimension tables | Primary keys referenced by fact table
Growth | Grows with each transaction | Relatively stable
Examples | Sales, profit, quantity | Product, customer, time


<p>Sources:   <a href="https://www.geeksforgeeks.org/computer-networks/difference-between-fact-table-and-dimension-table/">GeeksForGeeks</a>  <a href="https://www.simplilearn.com/fact-table-vs-dimension-table-article">Simplilearn</a>  <a href="https://builtin.com/articles/fact-table-vs-dimension-table">Built In</a></p>
<p>If you're designing a data warehouse or optimizing reporting pipelines, I can help scaffold modular schemas or benchmark star vs. snowflake layouts. Want to dive into that next?</p>
</body></html>