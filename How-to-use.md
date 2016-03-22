Loosely based off of bootstrap, the URMC Grid is a 12 column system that allows for rapid development of new layouts/templates in Kentico. 
<h2>Markup</h2>
The 'div' element can be used in place of the semantic elements if needed. When using an <aside>, only the "col" class is needed. 
 <pre>
	&lt;div class="row"&gt;
		&lt;div class="col-{Replace w/number of columns in row} col"&gt; 
			&lt;!-- Content --&gt;
		&lt;/div &gt;
	&lt;/div &gt;
</pre>

<h2>Adjustable Variables</h2>
<ul>
	<li>grid-columns: How many column the grid is based off of. Determines column width
	<li>row-padding: Padding of every row (vertical)
	<li>col-margin: Margin of each column
	<li>col-padding: Padding of each column 
</ul>

<h2>Row Classes</h2>
<ul>
	<li>plain: no box shadow
	<li>fluid: no margin, no max-width
	<li>no-pad: no padding
	<li>no-mar: no margins on ALL CHILD COLUMNS
	<li>no-mob: Hides element at mobile BP
</ul>
<h2>Column Classes</h2>
<ul>
	<li>plain: no box shadow or top/bottom padding
	<li>no-gut: no margin or padding
	<li>no-pad: no-padding
	<li>no-mar: no margin, must have same class applied to parent row
	<li>no-mob: Hides element at mobile BP
	<li><li>Column padding is doubled at the mobile level
</ul>
