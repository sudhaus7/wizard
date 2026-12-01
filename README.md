# TYPO3 Sudhaus7 Wizard

[![Latest Stable Version](https://img.shields.io/packagist/v/sudhaus7/sudhaus7-wizard.svg)](https://packagist.org/packages/sudhaus7/sudhaus7-wizard)
[![Build Status](https://github.com/endroid/qr-code/workflows/CI/badge.svg)](https://github.com/sudhaus7/sudhaus7-wizard/actions)
[![Total Downloads](https://img.shields.io/packagist/dt/sudhaus7/sudhaus7-wizard.svg)](https://packagist.org/packages/sudhaus7/sudhaus7-wizard)
[![Monthly Downloads](https://img.shields.io/packagist/dm/sudhaus7/sudhaus7-wizard.svg)](https://packagist.org/packages/sudhaus7/sudhaus7-wizard)

This is a TYPO3 extension with the extension key `sudhaus7_wizard`. With this extension a sitepackage can be extended to be able to completly clone an existing site by generating a wizard record, configuring the new name, url and user.

Changelog
0.5.23 (legacy-stable-05, TYPO3 12.4 and 13.4)
* Bugfixes backported from main:
  * Wizard server requests are retried unchanged (up to six attempts, pauses of 5, 15, 30, 60 and 120 seconds) and each failed attempt is logged as a warning. A failed POST is no longer retried as GET, which the server answers with "405 Method Not Allowed".
  * Running wizard tasks are counted instead of reading `rowCount()` of a SELECT, which is not reliable on SQLite and made a finished import look like a running one.
  * When the target file of a copy exists but is not indexed, the source file record is kept instead of writing a file reference without `uid_local`.
  * Table columns are checked through the Doctrine schema manager. This fixes an `ArgumentCountError` on current TYPO3 13.4 and the missing `t3_origuid` on cloned records on TYPO3 12.
  * Group relations of cloned records point to the clones again (e.g. "shortcut" content elements), and prefixed values like `tt_content_100` are split at the last underscore.
  * The DataHandler hooks are registered in `ext_localconf.php`, so they are no longer missing once the TCA is cached.
  * The German labels of the creator form are shown again; the default language file declares `source-language="en"`.
  * The contact e-mail of the creator form is required. If the status "ready" is not taken over, the editor now gets a warning naming the empty fields, or saying that the template rejected the configuration.
  * MM relations are copied without asking the connection for a new uid (fixes `NoIdentityValue` on TYPO3 13 and the missing sequence on PostgreSQL with TYPO3 12).
  * NULL is accepted in relation, backend user, file mount and link fields (fixes a `TypeError` on TYPO3 13).
* Functional tests run against TYPO3 12 and 13 on SQLite, MariaDB and PostgreSQL (`Build/Scripts/runTests.sh`).

0.4.0
* breaking change a Source has been defined from SourceInterface. Sources need now a connection to the CreateProcess. Upgrade your source by adding this code-snippet:
```php
use SUDHAUS7\Sudhaus7Wizard\CreateProcess;

protected ?CreateProcess $createProcess = null;

public function getCreateProcess(): CreateProcess
{
    if ($this->createProcess === null) {
        throw new \InvalidArgumentException('Create Process must be defined', 1715795482);
    }
    return $this->createProcess;
}

public function setCreateProcess( CreateProcess $createProcess ): void
{
    $this->createProcess = $createProcess;
}
```

0.2.0
* Breaking change: Update in WizardProcessInterface - in getTemplateBackendUserGroup and getTemplateBackendUser the CreateProcess Object is now added as a parameter. Please update your implementations for this Interface accordingly

```php

public function getTemplateBackendUser(CreateProcess $pObj): array;
public function getTemplateBackendUserGroup(CreateProcess $pObj): array;


```

0.2.0

* Breaking change: Update in WizardTemplateConfigInterface - please add at least the following lines to your implementations of this interface:

```php
public function modifyRecordTCA(array $TCA): array
{
    return $TCA;
}
```
