# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-10

### Changed
- The pack installs `hryvinskyi/magento2-customer-sign-in-api`, `-customer-sign-in`, `-customer-sign-in-frontend`,
  `-customer-sign-in-email`, `-customer-sign-in-passkey`, `-customer-sign-in-totp` and `-customer-sign-in-sms`
  `1.1.*`, and requires `hryvinskyi/magento2-client-address` `^1.1`, which the methods read the visitor's address
  from.

### Added
- Composer suggests `hryvinskyi/magento2-customer-sign-in-protection` and
  `hryvinskyi/magento2-customer-sign-in-set-up-confirmation`.

## [1.0.1] - 2026-12-09

### Added
- Composer suggests `hryvinskyi/magento2-customer-sign-in-gdpr` and
  `hryvinskyi/magento2-customer-sign-in-privacy-consent`.

## [1.0.0] - 2026-12-02

### Added
- The pack installs the four blocks `hryvinskyi/magento2-sms`, `hryvinskyi/magento2-verification-code`,
  `hryvinskyi/magento2-totp` and `hryvinskyi/magento2-webauthn`, and the family
  `hryvinskyi/magento2-customer-sign-in-api`, `-customer-sign-in`, `-customer-sign-in-frontend`,
  `-customer-sign-in-admin-ui`, `-customer-sign-in-persistent`, `-customer-sign-in-email`,
  `-customer-sign-in-passkey`, `-customer-sign-in-totp` and `-customer-sign-in-sms`, `1.0.*` each.
- The pack requires `hryvinskyi/magento2-rate-limit` `^1.1`, the first release with the rule API the family uses,
  and `hryvinskyi/magento2-clock` `^1.0`.
- The pack installs the bridges `hryvinskyi/magento2-customer-sign-in-checkout` and
  `hryvinskyi/magento2-customer-sign-in-login-as-customer`, `1.0.*` each.
