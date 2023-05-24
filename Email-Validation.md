https://www.usebouncer.com/how-to-verify-email-addresses/

Valid email address consist of two parts: a local part (i.e. username) and a domain, separated by a “@” character and follows following format local_part@domain.

Local part may be maximum 64 characters long and can consist of:
* uppercase and lowercase Latin letters A to Z a to z
* digits  to 9
* special characters !#$%&'*+-/=?^_`{|}~.
* dot . , however it should not be at the beginning or the end of local part and it should not be next to another dot

Domain can consist of -
* uppercase and lowercase Latin letters A to Z a to z
* digits  to 9
* hyphen - , however it should not be at the beginning or the end of the domain part
* dot . , used to separate parts of domain labels (subdomains, main domain, and top-level domain)

One could describe those rules in a form of Regular Expression that would look as follows:
```regex
[a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*@(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?
```