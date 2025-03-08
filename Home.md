# Data De-Identification
This project is intended to be a set of separate scripts to support de-identifying or obfuscating sensitive/personal information in a database. The scripts are written for `Microsoft SQL Server` but many of the functions will be `ISO` standard `T-SQL` to hopefully allow for a simple conversion to other relational database platforms.

The solution has the following de-identification rules:
- `Address` - Hide all or part of an address with either randomly generated parts or with a list of complete addresses.
    - Functions are set to support United States addresses, but a majority of the functions can be leveraged for addresses outside of the United States.
        - Address Line 1 and 2
        - City, State, Zip Code
    - **Random** - Hide all or part of an address with randomly generated parts. Perfect for if the address needs to be hidden and does not need to reflect a real address.
    - **Complete Address List** - A populated list of complete addresses, chosen at random. Allowing the real address to be hidden, but replaced with a real address for instances where address validation is important.
- `Birth Date` - Hide the birth date of a person while reasonably keeping the record in its original age range.
    - Supplied date is adjusted forward or backward a random number of days.
    - Default range is a maximum change of 3 years, but the range can be adjusted to match your specific needs.
- `Record Creation Date` - Hide when a record was created while keeping a semi-realistic distribution of data (no records are too old or too new to no longer reflect reality)
    - Supplied date is adjusted to a random day between now and a set time in the past.
    - Default range is between now and the past January 1st 2015, but the range can be adjusted to match your specific needs.
- `Email Address` - Hide an email address with a random email that belongs to a single domain. Ensuring that the de-identified email address will not go back to the original.
    - It is recommended that the domain all emails are created against belong to an domain that you own (EX: randomString@yourcompany.com), to help ensure that no emails are sent to an email address that happens to match what we generated.
- `Identifier Column` - For instances where an identifier that can be tracked back to a single person. Should the production identifier be exposed, the identifier can't be used to find the de-identified data that belongs to the same person and potentially expose harder to obfuscate data (likes notes or email content).
    - Our method is to create a mapping of "Original Identifier --> New Identifier" and then apply that rule everywhere in the database.
    - We will have built in functions for de-identifier `integer` (with and without the use of an `Identity`) and `GUID`/`UniqueIdentifier` identifiers.
        - However the method could be expanded to support other data types (Decimal, Alpha Numeric, Date/Time, etc...)
- `Person Name`
    - Randomly assign a new portion of a name (First Name, Middle Name/Initial and Last Name) to a record.
    - Project has a pre-defined list of some of the most common names in the United States but the list can be modified and the functions will auto-adjust to use the updated list.
- `Phone Number` - Hide a phone number by randomly generating a new one.
    - All phone numbers will be generated with a ###-555-### format to ensure the number can't be used to accidentally call/message a live number.
        - The functions support using multiple phone number formats to support how the data is typically stored in your system.
- `Static Text Field Replacement` - A set of functions to apply a single static string to larger text fields without having to go though and identify, parse and replace identifiable/sensitive information.
    - EX: "Large Text/Notes Field"
    - Optionally a prefix and suffix can be added to the generated value to help prevent the data from being identical everywhere. For instances like where a comment text is moved into a separate table, where the text has a unique constraint/index.
