# Confidentiality, Integrity, Availability
Comes from the National Institute of Standards and Technology (NIST).
## Confidentiality
* Equivalent to privacy. Some information is sensitive and should be secret / restricted.
* Measures are taken such as encryption (example. AES-256) to ensure that data is confidential.
* Security doesn't improve the quality of the data, and typically has added costs.
### Examples of missing confidentiality.
* Your organization has stored personal information of multiple patients, including but not limited to their social security number and banking details, this information is stolen by a disgruntled employee leaving the company.
* The domain admin credentials in the team password manager you use is leaked to the public and significant employee data as well as company data is stolen.
## Integrity
* Information is reliable only if that data is unaltered in transit. Information integrity must be protected by the appropriate means such as appropriate authentication, secure movement / transfer of the information, appropriate system hardening.
* A method to check integrity may be hash-based verification.
* Class documents by type, such as "confidential", "internal-use", "public-use", etc.
* Data integrity can be ensured by granting access on a need-to-know basis.
### Examples of missing integrity.
* You were given correct information, however, only a portion of it, the other portion is crucial and would have given you a completely different perspective.
* You download an disk image file of Debian Bookworm, however a Man in the middle attack occurs and the disk image file is modified, you install the OS and input important personal data, however later on your passwords are changed without your knowledge.
   - Tip: Always verify with a hash-based checksum. Make sure they are the same.
## Availability
* The ability to access information whenever needed at all times, whether you are an end user or a systems administrator. This affects all parties that need to access information. In a fast-paced world where an opportunity may be lost as quickly as it was given, it's important to be able to access needed information whenever necessary.
### Examples of missing availability.
* You are required to send an important email to push back a meeting, however your email client or system is down.
* Your team needs to access documents on a networked drive, however the drive has gone down as it is being replaced.
* You are in the process of accessing your team's homepage, however the homepage SSL certificate has expired and prompts you before accessing the page.

## Authentication and Authorization
### Various Techniques
* Proving who you are, such as with an identity card or passport.
* Verifying who you are, with biometrical data such as a fingerprint or facial data scan (iPhone Face ID.
     - Note that Law enforcement may require an individual to verify or access a device using a fingerprint or face ID.