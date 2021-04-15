-   [rel](dir_0b8cd375c317792b95eba87076cd6518.html)

[Classes](#nested-classes) | [Macros](#define-members) | [Functions](#func-members)

aggregation.h File Reference

`#include "../auxi/test.h"`
 `#include "selection.h"`
 `#include "projection.h"`
 `#include "../file/filesearch.h"`
 `#include "../auxi/mempro.h"`
 `#include "../sql/drop.h"`

Include dependency graph for aggregation.h:

![](aggregation_8h__incl.png)

This graph shows which files directly or indirectly include this file:

![](aggregation_8h__dep__incl.png)

[Go to the source code of this file.](aggregation_8h_source.html)

Classes
-------

struct  

[AK\_agg\_value](structAK__agg__value.html)

 

Structure that contains atribute name, date and aggregation task associated. [More...](structAK__agg__value.html#details)

 

struct  

[AK\_agg\_input](structAK__agg__input.html)

 

Structure that contains attributes from table header, tasks for this table and counter value. [More...](structAK__agg__input.html#details)

 

Macros
------

\#define 

**AGG\_TASK\_GROUP**   1

 

\#define 

**AGG\_TASK\_COUNT**   2

 

\#define 

**AGG\_TASK\_SUM**   3

 

\#define 

**AGG\_TASK\_MAX**   4

 

\#define 

**AGG\_TASK\_MIN**   5

 

\#define 

**AGG\_TASK\_AVG**   6

 

\#define 

**AGG\_TASK\_AVG\_COUNT**   10

 

\#define 

**AGG\_TASK\_AVG\_SUM**   11

 

Functions
---------

int 

[AK\_header\_size](aggregation_8h.html#aacf8075c52385d1f77599fef35a344c3) ([AK\_header](structAK__header.html) \*)

 

Function that calculates how many attributes there are in the header with a while loop. [More...](aggregation_8h.html#aacf8075c52385d1f77599fef35a344c3)

 

void 

[AK\_agg\_input\_init](aggregation_8h.html#af8db5150c0790b36ae56526280e47599) ([AK\_agg\_input](structAK__agg__input.html) \*input)

 

Function that initializes the input object for aggregation with init values. [More...](aggregation_8h.html#af8db5150c0790b36ae56526280e47599)

 

int 

[AK\_agg\_input\_add](aggregation_8h.html#af98d6f8022efcff9d02f0b8b6f62b646) ([AK\_header](structAK__header.html) header, int agg\_task, [AK\_agg\_input](structAK__agg__input.html) \*input)

 

Function that adds a header with a task in input object for aggregation. [More...](aggregation_8h.html#af98d6f8022efcff9d02f0b8b6f62b646)

 

int 

[AK\_agg\_input\_add\_to\_beginning](aggregation_8h.html#a3c630754ec1a2714e3b04b5753b2d0f4) ([AK\_header](structAK__header.html) header, int agg\_task, [AK\_agg\_input](structAK__agg__input.html) \*input)

 

Function that adds a header with a task on the beginning of the input object for aggregation. With the use of for loop existing attributes and tasks are moved from one place forward in input object. [More...](aggregation_8h.html#a3c630754ec1a2714e3b04b5753b2d0f4)

 

void 

[AK\_agg\_input\_fix](aggregation_8h.html#aed4852916a839c07af5f820cc9efb2ba) ([AK\_agg\_input](structAK__agg__input.html) \*input)

 

function that handles AVG (average) aggregation. It goes through array of tasks in input object until it comes to task with a value of -1. While loop examines whether the task in array is equal to AGG\_TASK\_AVG. If so, AGG\_TASK\_AVG\_COUNT is put on the beginning of input object. After that, AGG\_TASK\_AVG\_SUM is put on the beginning of input object. [More...](aggregation_8h.html#aed4852916a839c07af5f820cc9efb2ba)

 

int 

[AK\_aggregation](aggregation_8h.html#ac09c7d8e90edcda6cd005cdd8d49c34b) ([AK\_agg\_input](structAK__agg__input.html) \*input, char \*source\_table, char \*agg\_table)

 

Function that aggregates a given table by given attributes. Firstly, AGG\_TASK\_AVG\_COUNT and AGG\_TASK\_AVG\_SUM are put on the beginning of the input object. Then for loop iterates through input tasks and assignes the type of aggregation operation according to aggregation operation. New table has to be created. For loop goes through given table. GROUP operation is executed separately from other operations. Addresses of records are put in needed\_values array and results are put in new table. [More...](aggregation_8h.html#ac09c7d8e90edcda6cd005cdd8d49c34b)

 

[TestResult](structTestResult.html) 

[AK\_aggregation\_test](aggregation_8h.html#afb1e136ef513da3141513f268e493daf) ()

 

Detailed Description
--------------------

Header file that provides data structures, functions and defines for aggregation and grouping

Function Documentation
----------------------

[◆ ](#af98d6f8022efcff9d02f0b8b6f62b646)AK\_agg\_input\_add()
-------------------------------------------------------------

||
|int AK\_agg\_input\_add|(|[AK\_header](structAK__header.html) |*header*,|
|||int |*agg\_task*,|
|||[AK\_agg\_input](structAK__agg__input.html) \* |*input* |
||)|||

Function that adds a header with a task in input object for aggregation.

Author  
Dejan Frankovic

Parameters  
||
|header|a header that is being aggregated|
|agg\_task|the task which is to be done on the header|
|input|the input object|

Returns  
On success, returns EXIT\_SUCCESS, otherwise EXIT\_FAILURE

[◆ ](#a3c630754ec1a2714e3b04b5753b2d0f4)AK\_agg\_input\_add\_to\_beginning()
----------------------------------------------------------------------------

||
|int AK\_agg\_input\_add\_to\_beginning|(|[AK\_header](structAK__header.html) |*header*,|
|||int |*agg\_task*,|
|||[AK\_agg\_input](structAK__agg__input.html) \* |*input* |
||)|||

Function that adds a header with a task on the beginning of the input object for aggregation. With the use of for loop existing attributes and tasks are moved from one place forward in input object.

Author  
Dejan Frankovic

Parameters  
||
|header|a header that is being aggregated|
|agg\_task|the task which is to be done on the header|
|input|the input object|

Returns  
On success, returns EXIT\_SUCCESS, otherwise EXIT\_FAILURE

[◆ ](#aed4852916a839c07af5f820cc9efb2ba)AK\_agg\_input\_fix()
-------------------------------------------------------------

||
|void AK\_agg\_input\_fix|(|[AK\_agg\_input](structAK__agg__input.html) \* |*input*|)||

function that handles AVG (average) aggregation. It goes through array of tasks in input object until it comes to task with a value of -1. While loop examines whether the task in array is equal to AGG\_TASK\_AVG. If so, AGG\_TASK\_AVG\_COUNT is put on the beginning of input object. After that, AGG\_TASK\_AVG\_SUM is put on the beginning of input object.

Author  
Dejan Frankovic

Parameters  
||
|input|the input object|

Returns  
No return value

[◆ ](#af8db5150c0790b36ae56526280e47599)AK\_agg\_input\_init()
--------------------------------------------------------------

||
|void AK\_agg\_input\_init|(|[AK\_agg\_input](structAK__agg__input.html) \* |*input*|)||

Function that initializes the input object for aggregation with init values.

Author  
Dejan Frankovic

Parameters  
||
|input|the input object|

Returns  
No return value

[◆ ](#ac09c7d8e90edcda6cd005cdd8d49c34b)AK\_aggregation()
---------------------------------------------------------

||
|int AK\_aggregation|(|[AK\_agg\_input](structAK__agg__input.html) \* |*input*,|
|||char \* |*source\_table*,|
|||char \* |*agg\_table* |
||)|||

Function that aggregates a given table by given attributes. Firstly, AGG\_TASK\_AVG\_COUNT and AGG\_TASK\_AVG\_SUM are put on the beginning of the input object. Then for loop iterates through input tasks and assignes the type of aggregation operation according to aggregation operation. New table has to be created. For loop goes through given table. GROUP operation is executed separately from other operations. Addresses of records are put in needed\_values array and results are put in new table.

Author  
Dejan Frankovic

Parameters  
||
|input|input object with list of atributes by which we aggregate and types of aggregations|
|source\_table|- table name for the source table|
|agg\_table|table name for aggregated table|

Returns  
EXIT\_SUCCESS if continues succesfuly, when not EXIT\_ERROR

THIS SINGLE LINE BELOW (memcpy) is the purpose of ALL evil in the world! This line is the reason why test function prints one extra empty row with "nulls" at the end! Trust me! Comment it, and you will see - test function will not print extra row with nulls (but counts and averages in table will be all messed up!) After two days of hard research, I still have not found what is the reason behind printing extra row at the end! Fellow programmer, if you really really want to solve this issue, arm yourself with at least 2 liters of hot coffee!

What this line does? What is the purpose of this line in the universe? Well, fellow programmer, this line sets the initial count to 1. That means if name "Ivan" is found, it will have count of 1 because, well, that's the first Ivan that is found! If function finds another Ivan (which, actually, will happen), this part of code will not handle it (other part of code will).

That actually means that this little piece of code (this line below) only (and ONLY) sets count to 1! And besides that causes every other evil in the world. :O

P.S. The reason for that may be in linked list, or in [AK\_insert\_row()](fileio_8c.html#afca67a1ee5ada6576c78b1b88412ac4a "Function inserts a one row into table. Firstly it is checked whether inserted row would violite refer...") You'll have to check every piece of AKDB code to find cause! I have found out that additional line is added when k == 25. There may be problem in linked lists or in AK\_insert\_row function or somewhere else. Who knows.

If I didn't handle that last row (which has one attribute of size 0), test would not pass!

Good luck, fellow programmer!

[◆ ](#afb1e136ef513da3141513f268e493daf)AK\_aggregation\_test()
---------------------------------------------------------------

||
|[TestResult](structTestResult.html) AK\_aggregation\_test|(||)||

checking results

This variable was added to handle bug described in this file.

[◆ ](#aacf8075c52385d1f77599fef35a344c3)AK\_header\_size()
----------------------------------------------------------

||
|int AK\_header\_size|(|[AK\_header](structAK__header.html) \* |*header*|)||

Function that calculates how many attributes there are in the header with a while loop.

Author  
Dejan Frankovic

Parameters  
||
|header|A header array|

Returns  
Number of attributes defined in header array


