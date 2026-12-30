# Changelog
## 4.7.5
- security: update Drupal core from 11.4.12 to 11.4.15 (SA-CORE-2026-017, -018, -019, -020)
- update packages `drupal/core-composer-scaffold`, `drupal/core-project-message`,
  `drupal/core-recipe-unpack` and `drupal/core-recommended` from ^11.4.12 to ^11.4.15
- security: refresh the lock for `symfony/*` 7.4, `twig/*`, `guzzlehttp/*`, `egulias/email-validator`
  and `composer/installers`; `drupal/wisski` stays at `5ced2173`
- add `masterminds/html5` `2.15.1 as 2.12.0` (production and development `4.x`): Composer blocks 2.12.0
  (security advisories, fixed in 2.13.1), but `drupal/core-recommended` still requires `~2.12.0`.
  Remove the alias once `drupal/core-recommended` allows a fixed version.

## 4.7.4
- refresh `drupal/wisski` `4.x-dev` lock to `5ced2173` (pathbuilder import tags/cardinality,
  core settings schema, FakeTime tear-down, translated help HTML, PHPStan 2.3.7 API fixes)


## 4.7.3
- add package `cweagans/composer-patches` ^1.7
- patch `drupal/field_group` for horizontal tabs on Drupal >= 10.4 / 11.1 (field_group#3625536)

## 4.7.2
- update package `drupal/wisski_default_data_model` from ^3.1.2 to ^3.1.3

## 4.7.1
- update package `drupal/wisski_default_data_model` from ^3.1.1 to ^3.1.2

## 4.7.0
- update package `drupal/wisski_default_data_model` from ^3.1.0 to ^3.1.1
- fix the `nextcloud_webdav_mount` 2.1.0 dist checksum in the lock (same as 4.6.0/4.6.1)

## 4.6.3
- update package `drupal/wisski_default_data_model` from ^3.0.2 to ^3.1.0

## 4.6.2
- update package `drupal/wisski_default_data_model` from ^3.0.1 to ^3.0.2

## 4.6.1
- update package `drupal/wisski_default_data_model` from ^3.0.0 to ^3.0.1

## 4.6.0
- update package `drupal/colorbox` from ^2.2 to ^2.2.1
- update package `drupal/core-composer-scaffold` from ^11.4 to ^11.4.12
- update package `drupal/core-project-message` from ^11.4 to ^11.4.12
- update package `drupal/core-recipe-unpack` from ^11.4 to ^11.4.12
- update package `drupal/core-recommended` from ^11.4 to ^11.4.12
- update package `drupal/ddb_minimal_record_export` from ^1.0 to ^1.0.1
- update package `drupal/dependent_list` from ^1.3 to ^1.3.1
- update package `drupal/devel` from ^5.0 to ^5.5
- update package `drupal/dlf_aim_3d_viewer` from ^1.0 to ^1.0.2
- update package `drupal/ds` from ^3.32 to ^3.37
- update package `drupal/geofield` from ^10.3 to ^10.3.5
- update package `drupal/gin` from ^5.0 to ^5.0.16
- update package `drupal/health_check` from ^3.1 to ^3.2
- update package `drupal/image_effects` from ^5.0 to ^5.0.1
- update package `drupal/imagemagick` from ^5.0 to ^5.0.2
- update package `drupal/imce` from ^3.1 to ^3.1.5
- update package `drupal/leaflet` from ^10.2 to ^10.4.13
- update package `drupal/navigation_extra_tools` from ^1.3 to ^1.3.2
- update package `drupal/nextcloud_webdav_mount` from ^2.0 to ^2.0.1
- update package `drupal/openid_connect` from dev-3516375-implement-drush-commands to 3.0.0-alpha9
- update package `drupal/single_content_sync` from ^1.4 to ^1.4.19
- update package `drupal/sso_bouncer` from ^1.0 to ^1.0.1
- update package `drupal/wisski` from ^4.9.0 to 4.x-dev as 4.11.0
- update package `drush/drush` from ^13.7 to ^13.8
- remove repository `openid_connect-3516375`

## 4.3.0
- add `drupal/navigation_extra_tools` ^1.3
## 4.2.0
- update package `drupal/wisski_default_data_model` from ^2.0.4 to ^2.1.0
## 4.1.0
- update package `drupal/wisski` from ^4.5.0 to ^4.6.0
- update package `drupal/wisski_default_data_model` from ^2.0.3 to ^2.0.4
- update package `drupal/wisski_starter` from ^2.0.0 to ^2.1.0
## 4.0.2
- update package `drupal/wisski_default_data_model` from ^2.0.2 to ^2.0.3
## 4.0.1
- update package `drupal/wisski_default_data_model` from ^2.0.1 to ^2.0.2
## development/4.x
- add package `drupal/navigation_extra_tools` ^1.3
- pin `drupal/wisski` to `4.x-dev as 4.6.0`
- pin `drupal/wisski_default_data_model` to `2.x-dev as 2.1.0`
- pin `drupal/wisski_starter` to `2.x-dev as 2.1.0`
## 4.0.0
- add package `drupal/gin` ^5.0
- update package `drupal/conditional_fields` from dev-3495402-warning-trying-to to 4.0.0-alpha6
- update package `drupal/inline_entity_form` from ^3.0@RC to ^3.0
- update package `drupal/wisski` from dev-scs_base to ^4.5.0
- update package `drupal/wisski_default_data_model` from ^1.11 to ^2.0.1
- update package `drupal/wisski_starter` from ^1.1 to ^2.0.0
- remove repository `conditional_fields-3495402`
- remove repository `wisski`
## 3.7.0
- add package `drupal/devel` ^5.0
- update package `drupal/core-composer-scaffold` from ^11.3 <11.4 to ^11.4
- update package `drupal/core-project-message` from ^11.3 <11.4 to ^11.4
- update package `drupal/core-recipe-unpack` from ^11.3 <11.4 to ^11.4
- update package `drupal/core-recommended` from ^11.3 <11.4 to ^11.4
- update package `drupal/image_effects` from ^4.0 to ^5.0
- update package `drupal/imagemagick` from ^4.0 to ^5.0
- update package `drupal/nextcloud_webdav_mount` from ^1.6 to ^2.0
- update package `drupal/wisski_default_data_model` from ^1.10 to ^1.11
## 3.6.0
- add package `drupal/ddb_minimal_record_export` ^1.0
- remove package `drupal/wisski_default_data_model` ^1.9
- update package `drupal/wisski_default_data_model` from ^1.9 to ^1.10
## 3.5.1
- update package `drupal/core-composer-scaffold` from ^11.4 to ^11.3 <11.4
- update package `drupal/core-project-message` from ^11.4 to ^11.3 <11.4
- update package `drupal/core-recipe-unpack` from ^11.4 to ^11.3 <11.4
- update package `drupal/core-recommended` from ^11.4 to ^11.3 <11.4
## 3.5.0
- update package `drupal/core-composer-scaffold` from ^11.3 to ^11.4
- update package `drupal/core-project-message` from ^11.3 to ^11.4
- update package `drupal/core-recipe-unpack` from ^11.3 to ^11.4
- update package `drupal/core-recommended` from ^11.3 to ^11.4
## development/3.x
- allow `symfony/runtime` Composer plugin (required when floating update resolves Drupal 11.4+)
- remove `composer.lock` from development track (unpinned; resolved at image build time)
## 3.4.2
- refresh `composer.lock` shasum for `drupal/dlf_aim_3d_viewer` 1.0.2 (drupal.org re-packaged the release zip)
## 3.3.1
- update package `drupal/wisski_default_data_model` from 1.8.1 to 1.8.2
## 3.1.1
- restore package `drupal/wisski_default_data_model` ^1.6
- restore package `drupal/wisski_starter` ^1.1
- restore repository `wisski_default_data_model`
- restore repository `wisski_starter`
- add `drupal-recipe-unpack` ignore list so recipes stay in the manifest and install to `recipes/` at image build time
## 3.1.0
- add package `drupal/dependent_list` ^1.3
- remove package `drupal/wisski_default_data_model` ^1.6
- remove package `drupal/wisski_starter` ^1.1
- update package `drupal/colorbox` from ^2.1 to ^2.2
- remove repository `wisski_default_data_model`
- remove repository `wisski_starter`
## 1.1.0
- change drupal versions to 11.3
## 1.0.1
- no changes just for testing if composer updates
## 1.0.0
- initial release
