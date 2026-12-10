# Zabbix custom themes

Seasonal themes for the Zabbix frontend.

## Halloween theme 🎃

The zip contains a separate build for each released line, each made from that version’s own source: 6.0, 7.0, 7.4 and 8.0. 
Each build has two files that go into the frontend folder (the one with zabbix.php, usually /usr/share/zabbix or /usr/share/zabbix/ui):

assets/styles/halloween-theme.css
include/classes/core/APP.php: replaces the stock, empty APP.php so “Halloween” appears in the theme list.

**To install:**

**Script:** run sudo sh install.sh. 
It finds the frontend folder, reads the Zabbix version, copies the right build and backs up APP.php. 
If your APP.php already has custom code, it leaves that file alone and tells you what to add by hand. 

sudo sh install.sh --uninstall removes the theme and restores the backup.

**By hand:** sudo cp -r 7.0/* /usr/share/zabbix/, using the folder for your version.

Then pick it under User settings → Profile → Theme, or set it for everyone under Administration → General → GUI.

Things to know:

Versions without their own build: 6.2/6.4 use the 6.0 build and 7.2 uses the 7.0 build.
They should be close, but I didn’t build those versions separately.

## Winter holidays theme ❄️

**zabbix-winter-theme.zip** is a seasonal look for Zabbix 8.0. Unlike the Halloween theme it is a frontend module, so nothing in Zabbix itself is edited, it works on top of whatever theme each user has picked, and you switch it off after the holidays with one click.

Dark, Dark blue and Dark (classic) become **Silent Night**: midnight navy, ice-blue links and pine-green buttons.
Blue and Blue (classic) become **Frosty Morning**: icy white, a pine-green sidebar and cranberry-red buttons.
The high-contrast themes are left as they are.

Every theme also gets string lights under the page header, a snow-capped logo, a decorated tree, a snowman and gift boxes in the bottom-left corner of the sidebar, and light snowfall. Click the snowman to turn the snow off or on; each browser remembers the choice. Severity and status colours are never changed, and people who ask their system for reduced motion get no snowfall by default.

![Silent Night on the Dark blue theme](preview-winter-night.png)

![Frosty Morning on the Blue theme](preview-winter-frost.png)

**To install:**

**Script:** unzip the archive and run sudo sh install.sh.
It finds the frontend folder (the one with zabbix.php), checks that it is Zabbix 8.0 and copies the winter-holidays folder into its modules folder.

**By hand:** sudo cp -r winter-holidays /usr/share/zabbix/modules/, using the modules folder next to zabbix.php.

Then go to Administration → General → Modules, click Scan directory and enable Winter holidays theme.

**To remove:** disable the module under Administration → General → Modules, then run sudo sh install.sh --uninstall (or delete the modules/winter-holidays folder).

Things to know:

It is built for Zabbix 8.0 only. The installer refuses older versions.
