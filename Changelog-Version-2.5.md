# Upgrade

Upgrade the extension via ExtensionManager (or composer).

## Upgrade from pagenotfoundhandling v2.4.x:

* Check requirements:
  * PHP: `>=7`
  * TYPO3: `v8.7` or `v9.5`
* In TYPO3 v9 only: make sure there are no errorHandlers registered for errorCode values 404 and 403 in Site Configuration. Because they would supersede this extension (https://docs.typo3.org/p/aaw-team/pagenotfoundhandling/2.5/en-us/Administration/Index.html#installation).

# Changes

## Version 2.5.4

Release date: 2020-03-11

View changes: <https://github.com/aaw-team/pagenotfoundhandling/compare/2.5.3...2.5.4>

    091fd24 [RELEASE] Release version 2.5.4
    b099503 [BUGFIX] Make composer.json valid
    2d508d8 [TASK] Raise version to 2.5.4-dev

## Version 2.5.3

Release date: 2019-10-22

View changes: <https://github.com/aaw-team/pagenotfoundhandling/compare/2.5.2...2.5.3>

    02f287a [RELEASE] Release version 2.5.3
    f0bf1c7 [BUGFIX] Make sure to have a valid Site object available
    d627a11 [TASK] Raise version 2.5.3-dev

## Version 2.5.2

Release date: 2019-06-24

View changes: <https://github.com/aaw-team/pagenotfoundhandling/compare/2.5.1...2.5.2>

    a10a71f [RELEASE] Release version 2.5.2
    af48734 [BUGFIX] Fix language handling in TYPO3 > v9.2
    30249d4 [BUGFIX] Do not allow setting headers beginning with HTTP/
    8e2b9f7 [TASK] Raise version to 2.5.2-dev

## Version 2.5.1

Release date: 2019-06-14

View changes: <https://github.com/aaw-team/pagenotfoundhandling/compare/2.5.0...2.5.1>

    258b450 [RELEASE] Release version 2.5.1
    b0f5a6e [TASK] Update documentation
    02f2cd8 [TASK] Change documentation URL in other places as well
    fd19a7b [TASK] Change documentation URL
    ff8304d [TASK] Raise version to 2.5.1-dev

## Version 2.5.0

Release date: 2019-06-13

View changes: <https://github.com/aaw-team/pagenotfoundhandling/compare/2.4.6...2.5.0>

    108abc1 [RELEASE] Release version 2.5.0
    c77dd09 [TASK] Add TYPO3 v9 compatibility
    0ec6449 [TASK] Raise version to 2.5.0-dev
    242f1da [TASK] Add link to troubleshooting page to README
    1f66361 [TASK] Raise version to 2.4.7-dev
