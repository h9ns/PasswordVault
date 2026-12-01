README.md
# Password Vault Checker

A password manager written in Java. It saves logins (site, username, password) in an
encrypted database, so they are still there the next time the app starts. It also rates
how strong each password is, checks passwords against a list of commonly used passwords,
and can generate a strong password. The graphical interface will be built with JavaFX
in a later step.

## Design

The UML class diagram is in `password-vault.puml` (PlantUML). It covers the logic only,
with no JavaFX classes.
