# Patron Example
Busy Bee is a new Metropolitan Museum of Art staff member.
* Department is IS & T. 
* Staff ID is 7777777. 
* They are registering July 7, 2018. 
* Expiration. Their account will expire in two weeks. (A short expiration is desirable because library staff will want to update the account if/when the staff member visits the library.)

The following elements are stored as patron codes. Patron codes would come from lookup tables. The lookup tables are listed on the 'mapping' pages of this Wiki.

| Field         | Usage             | Value | Comment                    |
| ------------- | ------------------| -----:|:-------------------------- |
| pcode1        |institution        |    "h"| Metropolitan Museum of Art |
| pcode2        |roles              |    "z"| MMA Staff                  |
| pcode3        |department         |     30| IST                        |
| patronType    |library patron type|      2| Staff                      |

The Staff ID will be stored in the “barcodes” field as a string.

The Sierra Add Patron API accepts requests in JSON format. The example person record in the required JSON format is provided here. Date format is a string in YYYY-MM-DD form.

**JSON FORMAT**
<PRE>
{
  "names": [
    "Bee, Busy"
  ],
  "barcodes": [
    "7777777"
  ],
  "expirationDate": "2018-07-21",
  "emails": [
    "busy.bee@metmuseum.org"
  ],
  "patronType": 2,
  "patronCodes": {
    "pcode1": "h",
    "pcode2": "z",
    "pcode3": 30,
    "pcode4": 0
  },
  "addresses": [
    {
      "lines": [
        "99 North Field Park",
        "Hudson Valley, NY 10101"
      ],
      "type": "h"
    }
     ]
} 
</PRE>