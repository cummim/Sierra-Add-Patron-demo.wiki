This Wiki provides specifications for submitting basic information about new staff members (from WorkDay / Active Directory) to the library's Sierra database via Innovative Interfaces' Sierra Add Patron API. 

Several elements must be mapped from a text string to a character code or number (pcode1, pcode2, pcode3, patronType, role, institution). The mapping specifications are provided in this Wiki.

An example of a Python script that uses the API (demo.py) is provided in the **code page** of this repository. The sample script has a hard-coded dummy patron that demonstrates the JSON structure expected by the API.
