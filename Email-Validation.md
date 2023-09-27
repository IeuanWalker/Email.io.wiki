Valid email address consist of two parts: a local part (i.e. username) and a domain, separated by a “@” character and follows following format local_part@domain.

You can find the validation logic here - https://github.com/IeuanWalker/Email.io/blob/master/Scr/Domain/Utilities/EmailAddressUtil.cs 

And you can find all the tests ran here - https://github.com/IeuanWalker/Email.io/blob/master/Tests/UnitTests/Domain/Utilities/EmailAddressUtil_Test.cs

## Local part
* Max 64 characters
* Characters allowed _(regex used to check - ``` @"^[A-Za-z0-9!#$%&'*+\-/=?^_`{|}~.]+$ ```)_ -
   * uppercase and lowercase Latin letters A to Z a to z
   * digits 0 to 9
   * special characters !#$%&'*+-/=?^_`{|}~.
* Full stop cannot be at the start or the end
* Cannot have multiple consecutive full stops
   * Regex used to check `@"\.{2,}"`

## Domain part
* Max 255 characters
* uppercase and lowercase Latin letters A to Z a to z
* digits 0 to 9
* hyphen - , however it should not be at the beginning or the end of the domain part
* dot . , used to separate parts of domain labels (subdomains, main domain, and top-level domain)
* Specifically i use 3 different regexes, and the domain must match one of them -
   * Standard domain regex - `@"^(?!:\/\/)([a-zA-Z0-9][a-zA-Z0-9-]{0,62}\.)+[a-zA-Z0-9][a-zA-Z0-9-]{0,62}$"`
   * IPv4 regex - `@"^\[(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\]$"`
   * [IPv6 string literal](https://www.rfc-editor.org/rfc/rfc5321#section-4.1.3:~:text=Snum%203(%22.%22%20%20Snum)-,IPv6%2Daddress%2Dliteral,-%3D%20%22IPv6%3A%22%20IPv6%2Daddr) regex - `@"(([0-9a-fA-F]{1,4}:){7,7}[0-9a-fA-F]{1,4}|([0-9a-fA-F]{1,4}:){1,7}:|([0-9a-fA-F]{1,4}:){1,6}:[0-9a-fA-F]{1,4}|([0-9a-fA-F]{1,4}:){1,5}(:[0-9a-fA-F]{1,4}){1,2}|([0-9a-fA-F]{1,4}:){1,4}(:[0-9a-fA-F]{1,4}){1,3}|([0-9a-fA-F]{1,4}:){1,3}(:[0-9a-fA-F]{1,4}){1,4}|([0-9a-fA-F]{1,4}:){1,2}(:[0-9a-fA-F]{1,4}){1,5}|[0-9a-fA-F]{1,4}:((:[0-9a-fA-F]{1,4}){1,6})|:((:[0-9a-fA-F]{1,4}){1,7}|:)|fe80:(:[0-9a-fA-F]{0,4}){0,4}%[0-9a-zA-Z]{1,}|::(ffff(:0{1,4}){0,1}:){0,1}((25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])\.){3,3}(25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])|([0-9a-fA-F]{1,4}:){1,4}:((25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])\.){3,3}(25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9]))"`


[https://www.mailboxvalidator.com/resources/articles/acceptable-email-address-syntax-rfc/](https://www.mailboxvalidator.com/resources/articles/acceptable-email-address-syntax-rfc/)

