Welcome to the opFileManagePlugin wiki!

## How to install
<pre>
$ cd $openpne_dir/plugins
$ mysql -uroot $dbname -p -e "INSERT INTO sns_config (name, value) VALUES ('opFileManagePlugin_needs_data_load', '1');"
$ git clone https://github.com/amashigeseiji/opFileManagePlugin.git
$ cd ../
$ php symfony openpne:migrate --target=opFileManagedPlugin
$ php symfony plugin:publish-assets
</pre>