# MagedIn_Shipping

## Description

Base module of the MagedIn shipping methods. It adds one group to the delivery methods page of the Magento admin, and
the MagedIn shipping methods show their settings inside it.

It is installed together with a MagedIn shipping method. Alone, it changes nothing in the store.

## Features

- "Delivery Methods by MagedIn Technology" group in the store configuration, with the MagedIn logo.
- The group is hidden while no MagedIn shipping method is installed. A method whose **Enabled** setting is "No" still
  appears, so that it can be set up.
- Texts in English and Brazilian Portuguese.

## Requirements

- Magento 2 with the `Magento_Shipping` module.

## Installation

Composer installs this module with the shipping methods that need it. To install it alone:

```bash
composer require magedin/module-shipping
bin/magento module:enable MagedIn_Shipping
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

## Manual Installation

Copy the files to `app/code/MagedIn/Shipping` and run the `bin/magento` commands above.

## Configuration

The module has no settings of its own. The settings of the shipping methods are in
`Stores > Configuration > Sales > Delivery Methods > Delivery Methods by MagedIn Technology`.

## Usage

Enable a MagedIn shipping method and set it up in the group above.

## Technical Implementation

The module has no PHP logic, database tables, API or storefront files. It has:

| File | Purpose |
|---|---|
| `etc/adminhtml/system.xml` | Declares the group `carriers/magedin` |
| `view/adminhtml/web/css/source/module/_config.less` | Shows the logo in the header of the group |
| `i18n/*.csv` | Texts of the group |

## Customization

To add a shipping method to the group:

1. Require `magedin/module-shipping` in `composer.json` and add `MagedIn_Shipping` to the `sequence` of `etc/module.xml`.
2. Add a group in `etc/adminhtml/system.xml`:

```xml
<section id="carriers">
    <group id="magedin">
        <group id="my_carrier" translate="label" type="text" sortOrder="10" showInDefault="1" showInWebsite="1"
               showInStore="1">
            <label>My Carrier</label>
            <field id="active" translate="label" type="select" sortOrder="10" showInDefault="1" showInWebsite="1"
                   showInStore="1">
                <label>Enabled</label>
                <source_model>Magento\Config\Model\Config\Source\Yesno</source_model>
                <config_path>carriers/my_carrier/active</config_path>
            </field>
        </group>
    </group>
</section>
```

Every field needs a `config_path` that starts with `carriers/<carrier code>/`. Without it, Magento saves the value in
`carriers/magedin/my_carrier/...`, where the shipping method does not read it.

Use plain text in the labels. The admin search shows HTML tags as code.

### Unit tests

From the Magento root directory:

```bash
vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/MagedIn/Shipping/Test/Unit
```

## Troubleshooting

- **The group does not appear:** no module of a MagedIn shipping method is enabled. Check `bin/magento module:status`.
- **The logo does not appear:** deploy the static files of the admin again and clean the cache.

## Support

support@magedin.com

## Changelog

See [CHANGELOG.md](https://github.com/magedin/magento2-module-shipping/blob/master/CHANGELOG.md).
