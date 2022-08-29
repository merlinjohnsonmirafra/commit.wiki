
**Difference between structure and union**

sr. no. |**structure**|**Union**|  
|:--|:---------------------- | :-------------| 
|1.| struct keyword is used to create structure variable | Union keyword is used to define union variable |      
|2.| Handle different types of element at a time |Handle single type of element at a time|   
|3.| Each structure element gets memory separately | Every element share the memory space separately|  
|4.| The value of element doesn't get changed when other elements change. | The element value will get changed  when other element value changes|  
|5.| Structure variable size is same or greater than sum of elements| The size of union variable is same as the size of largest dataype|   

**Difference of packed structure and Unpacked structure**  

sr. no. |**Packed structure**|**Unpacked structure**|  
|:--|:---------------------- | :-------------| 
|1.|struct packed  keyword is used for define packed structure| struct keyword is used for define unpacked structure|      
|2.|Smaller memory footprint because of single bit data declaration| Larger memory footprints because it includes all dataypes|   
|3.|string datatype cannot be used and only packed datatypes and integer dataypes allowed| All datatypes can be used.|  
|4.|It is used in RTL code because it can synthesis the code |It is not used in RTL code because it cannot synthesis by synthesis tool|   
|5.|Entire structure packed together without memory gaps |Unpacked structure doesnot have a packing structure |      
|6.|  |  |   






