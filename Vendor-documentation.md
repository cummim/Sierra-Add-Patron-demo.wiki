This page provides the _complete_ spefication of patron records in Sierra. Documentation from Innovative Interfaces is available at [Sierra API documentation](https://techdocs.iii.com/sierraapi/Content/zAppendix/patronObjectExample.htm)

The WorkDay/Active Directory to Sierra project only requires a subset of these elements.


<PRE>
PatronObject {
emails (array[string], optional): a list of the patron's emails (must include all applicable email addresses for the patron),
names (array[string], optional): a list of the patron's names (must include all applicable names for the patron),
addresses (array[Address], optional): a list of the patron's addresses (must include all applicable addresses for the patron),
phones (array[Phone], optional): a list of the patron's phone numbers (must include all applicable phone numbers for the patron),
pin (string, optional): the patron's Personal Identification Number,
barcodes (array[string], optional): patron's barcode,
patronType (integer, optional): the patron type code,
expirationDate (string, optional): the expiration date of the patron's borrowing privileges in ISO 8601 format (yyyy-MM-dd),
birthDate (string, optional): the patron's date of birth in ISO 8601 format (yyyy-MM-dd),
patronCodes (Codes, optional): a list of patron codes,
blockInfo (Block, optional): patron block information,
uniqueIds (array[string], optional): the patron's unique IDs,
pMessage (string, optional): the patron's message,
homeLibraryCode (string, optional): the patron's home library,
langPref (string, optional): the patron's language preference,
fixedFields (map[integer, FixedField], optional): the fixed-length fields from the patron record,
varFields (array[VarField], optional): the variable-length fields from the patron record
}
Address {
lines (array[string]): an address line,
type (Char): the address type (a,h)
}
Phone {
number (string): a phone number,
type (Char): the phone type (t,p,o)
}

Codes {
pcode1 (string, optional): a library-defined patron data field,
pcode2 (string, optional): a library-defined patron data field,
pcode3 (integer, optional): a library-defined patron data field,
pcode4 (integer, optional): a library-defined patron data field (CME only)
}
Block {
code (string, optional): a manual patron block code,
until (string, optional): the date until which the patron is blocked from using library services, in ISO 8601 format (yyyy-MM-dd)
}
FixedField {
label (string): the customizable label for the field,
value (FixedFieldVal, optional): the stored value of the field (can be a String, LocalDate, DateTime, Boolean, Long, or Decimal depending on the field),
display (string, optional): the display value of the field
}
FixedFieldVal {
value (T): the value of the field (can be a String, LocalDate, DateTime, Boolean, Long, or Decimal depending on the field)
}
VarField {
fieldTag (Char): the Innovative variable-length field type tag,
marcTag (string, optional): the MARC tag,
ind1 (Char, optional): the first MARC indicator, if present,
ind2 (Char, optional): the second MARC indicator, if present,
content (string, optional): the field content for varfields with no subfields,
subfields (array[SubField], optional): a list of subfields, if present
}
SubField {
tag (Char): a subfield code,
content (string): the subfield content
}
</PRE>