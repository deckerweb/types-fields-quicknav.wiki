# Settings and daily use

[Documentation](Home) · [Deutsch](SETTINGS-de)

## First steps

1. Activate a supported provider and Types & Fields QuickNav.
2. Open **Settings → Types & Fields QuickNav**. The toolbar shortcut is **QuickNav Settings**.
3. Open the Providers and navigation, Add-ons or General settings tab. Save each tab before switching; other sections remain unchanged.
4. Choose providers and individual destinations, then save.

An active badge describes the detected plugin runtime. Availability describes accessible navigation destinations. A plugin can be active without an accessible destination. Missing modules, absent administration screens or insufficient permissions can cause this. Saved preferences remain available when a module returns.

![Providers and navigation in the settings tabs.](https://raw.githubusercontent.com/wiki/deckerweb/types-fields-quicknav/screenshots/settings-en.png)

Providers and navigation in the settings tabs.

## Provider cards and add-ons

Provider switches control the corresponding toolbar branch. Expand menu items to choose destinations. Unavailable items do not create broken links.

The separate Add-ons section shows the parent provider and each add-on's status. Selected ACF add-ons are off by default. Their links require the add-on switch, the parent-provider switch, an active compatible provider and sufficient permissions. These switches do not activate or configure the add-on itself.

![Control add-ons and their toolbar visibility separately.](https://raw.githubusercontent.com/wiki/deckerweb/types-fields-quicknav/screenshots/addons-en.png)

Control add-ons and their toolbar visibility separately.

## General

Frontend toolbar navigation is off by default. Registered administration-menu destinations are available in the administration area; the frontend includes verified definition post types and optional content lists.

Content lists are a separate opt-in, off by default. They open entries of registered custom post types rather than provider definitions. Internal definition types are excluded.

![General settings for the toolbar, content lists and access.](https://raw.githubusercontent.com/wiki/deckerweb/types-fields-quicknav/screenshots/general-en.png)

General settings for the toolbar, content lists and access.

## Exclude roles or users

Under General, select roles and/or enter exact WordPress usernames separated by commas or new lines. A match against any selected role or a selected user hides the entire QuickNav toolbar entry, including its settings shortcut. There is no administrator exception. An account with multiple roles is excluded if any one role matches.

These exclusions only affect this plugin's navigation. They do not revoke provider permissions or hide other WordPress menus. The settings page remains accessible to accounts with `manage_options`, allowing exclusions to be corrected. Unknown usernames produce an error and preserve the previous user selection. On multisite, settings and exclusions apply separately to each website.

## Removal

Settings are preserved by default. Enable the explicit deletion option before uninstalling if you want this website's QuickNav option removed. Provider data and content are never deleted. Shared deckerweb Library data follows the Library's separate settings.

## Settings in focused tabs

Switch between Providers and navigation, Add-ons and General. Each tab has its own URL and works without JavaScript; saving changes only that section.

## Toolbar icons

Local Lucide icons identify the main entry, providers, content lists and QuickNav settings. Text labels remain complete; the symbols are decorative.

## Convenience and resources

**General** uses separate cards for toolbar display, content lists, role/user exclusions and uninstall data. Choose from 20 local Lucide symbols for the main entry; providers use different layout symbols. The main icon has exactly one 6 px text gap.

**Show resource links for integrations** starts off. When enabled, official documentation, separate developer references and verified YouTube channels appear where available, in one native secondary toolbar group per integration. Links announce a new tab. A WordPress.org plugin page is the fallback when no independent documentation is available. Resources follow provider/add-on switches and permission checks; they do not create an otherwise empty provider branch. No external document or video is prefetched.

For **Content lists**, checked means shown. Enable the feature, then select the lists to display. Legacy exclusions are converted. After saving, new types stay unselected and choices for temporarily inactive types are retained. Filtering and Select shown/Clear shown affect visible matches only. Individual native checkboxes still work without JavaScript.

Master switches retain their subchoices. A quiet background identifies resting settings; controls stay editable. Provider counts distinguish selected available targets from retained unavailable choices. Add-ons remain separate. Only established capability failures say No permission; an absent registered menu has an intentionally broader explanation.

Changing tabs with unsaved edits asks for confirmation. Closing/reloading uses the browser's own warning; wording and display depend on browser policy. Saving does not trigger the warning. Without JavaScript, save before changing pages.

## Custom main label

Under General → Toolbar display, change the main entry label for this website. Leave the field empty and save to restore the translated default. The main icon choice is independent.
