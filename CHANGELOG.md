# Changelog

## [3.0.3](https://github.com/palasthotel/wp-grid/compare/v3.0.2...v3.0.3) (2026-12-17)


### Bug Fixes

* align the grid editor with the admin menu on RTL pages ([1fc11b7](https://github.com/palasthotel/wp-grid/commit/1fc11b721a09ed3b83868f34627b418a899bc92f))
* update the grid library to 3.3.0 ([d078360](https://github.com/palasthotel/wp-grid/commit/d07836088c05f6a27887ac61ba2ba69ac20d808d))
* update the grid library to 3.3.0, Tested up to 7.2 ([f304e88](https://github.com/palasthotel/wp-grid/commit/f304e88f8c0e1dda3a58bf2ad30d1215ae837ce4))
* update the grid library to 3.3.1 ([dc39778](https://github.com/palasthotel/wp-grid/commit/dc3977851324f3ec5d3623b8327587c4ba263411))
* update the grid library to 3.3.2 ([ce2bc89](https://github.com/palasthotel/wp-grid/commit/ce2bc89bdb542baf6d2c7b1b0be982adc54e08e0))

## [3.0.2](https://github.com/palasthotel/wp-grid/compare/v3.0.1...v3.0.2) (2026-10-14)


### Bug Fixes

* filter grid content from users who may not post unfiltered HTML ([87de783](https://github.com/palasthotel/wp-grid/commit/87de7833d9f75e7b582a17b8de94623ed6443c12))

## [3.0.1](https://github.com/palasthotel/wp-grid/compare/v3.0.0...v3.0.1) (2026-10-12)


### Bug Fixes

* **deps:** bump palasthotel/grid from 3.0.0 to 3.1.1 in /public ([12888f8](https://github.com/palasthotel/wp-grid/commit/12888f80bf6f22e5ab9cd1b23050374dfb4486b6))
* **deps:** bump palasthotel/grid from 3.0.0 to 3.1.1 in /public ([fa029c8](https://github.com/palasthotel/wp-grid/commit/fa029c84b343df9fbf4119fa27b48f116a5d5700))
* update the grid library to 3.1.1 ([9cb7e93](https://github.com/palasthotel/wp-grid/commit/9cb7e93b7b75369d1f0dd109d02648f44aae6f6d))

## [3.0.0](https://github.com/palasthotel/wp-grid/compare/v2.3.2...v3.0.0) (2026-10-05)


### ⚠ BREAKING CHANGES

* **deps:** Grid needs PHP 8.2 and WordPress 6.1 or later.

### Features

* find posts by the words of their title, in any order ([42aa220](https://github.com/palasthotel/wp-grid/commit/42aa2202e49a559e8eb72319e8da01ac94696a60))
* show the post's status in the grid editor ([2cd09aa](https://github.com/palasthotel/wp-grid/commit/2cd09aad352ef48f3df6179cd61595554fb67a30))


### Bug Fixes

* always list every grid right on the privileges screen ([e78c26f](https://github.com/palasthotel/wp-grid/commit/e78c26f8df48ad6d70dc546bc479acd40a35a48e))
* ask in a dialog before deleting reusable boxes and containers ([#136](https://github.com/palasthotel/wp-grid/issues/136)) ([31bd933](https://github.com/palasthotel/wp-grid/commit/31bd933eb0cb7827ad88d7f5a06e3797aa10cb3f))
* check a nonce on the privileges screen and the grid copy action ([a01cb5c](https://github.com/palasthotel/wp-grid/commit/a01cb5c80250e01b008fc242dc326ff662bbb641))
* check the nonce and the post's edit permission in the editor endpoint ([6903a37](https://github.com/palasthotel/wp-grid/commit/6903a37277258071d1da98c521382def12831094))
* delete reusable boxes and containers again, after checking a nonce ([da93847](https://github.com/palasthotel/wp-grid/commit/da93847777cd84b0851ab9227d757c0a57531cb3))
* **deps:** get the grid library 3.0 through Composer ([14e9f14](https://github.com/palasthotel/wp-grid/commit/14e9f14ea6dd4ced0a9e05807a3c581a809c159f))
* give the hidden admin pages a title ([dd5af64](https://github.com/palasthotel/wp-grid/commit/dd5af64ca59827477d5b0228df8d387722953475))
* open the grid editor only for posts the user may edit ([926bbfc](https://github.com/palasthotel/wp-grid/commit/926bbfc26ca5a12e61729d61aab07f496ab9f4d6))
* render nothing for post boxes without a post ([c2814a0](https://github.com/palasthotel/wp-grid/commit/c2814a0423da3db58e0f96d40e4ef6280e72bcf7))
* save boxes and grids that contain emoji ([e07993b](https://github.com/palasthotel/wp-grid/commit/e07993ba2047265e193fe2568d1f1f155de8cfe9))
* search posts by title with any characters ([d288db4](https://github.com/palasthotel/wp-grid/commit/d288db4567699141e4fd8a89c574f717d2abda0d))
* send the privileges and reusable element screens to admin.php instead of tools.php ([36a95ec](https://github.com/palasthotel/wp-grid/commit/36a95ec7690e46694152e4faf85eb2015e6eb396))
* show box errors in the front end only to people who can fix them ([c5946ee](https://github.com/palasthotel/wp-grid/commit/c5946eea976157cbefaadd29952cb95f4d05925e))
