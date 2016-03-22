Loosely based off of bootstrap, the URMC Grid is a 12 column system that allows for rapid development of new layouts/templates in Kentico. 
==Markup==
The <nowiki><div></nowiki> element can be used in place of the semantic elements if needed. When using an <aside>, only the "col" class is needed. 
 <nowiki>
<div class="row">
    <div class="col-{Replace w/number of columns in row} col"> 
        <!-- Content -->
    </div >
</div >
</nowiki>

==Adjustable Variables==
*grid-columns: How many column the grid is based off of. Determines column width
*row-padding: Padding of every row (vertical)
*col-margin: Margin of each column
*col-padding: Padding of each column 

==Row Classes==
*plain: no box shadow
*fluid: no margin, no max-width
*no-pad: no padding
*no-mar: no margins on ALL CHILD COLUMNS
*no-mob: Hides element at mobile BP

==Column Classes==
*plain: no box shadow or top/bottom padding
*no-gut: no margin or padding
*no-pad: no-padding
*no-mar: no margin, must have same class applied to parent row
*no-mob: Hides element at mobile BP
**Column padding is doubled at the mobile level
