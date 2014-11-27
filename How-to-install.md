* プラグインチャンネルサーバーからインストールする（通常の手順）  

<pre>
$ php symfony opPlugin:install opFileManagePlugin -r 0.9.6.2
$ php symfony openpne:migrate --target=opFileManagePlugin
</pre>


* Github から手動でインストールする  

<pre>
$ cd $openpne_dir/plugins
$ git clone https://github.com/amashigeseiji/opFileManagePlugin.git
$ cd opFileManagePlugin
$ git checkout 0.9.6.2
$ cd ../../
$ mysql -uroot $dbname -p -e "INSERT INTO sns_config (name, value) VALUES ('opFileManagePlugin_needs_data_load', '1');"
$ php symfony openpne:migrate --target=opFileManagedPlugin
$ php symfony plugin:publish-assets
</pre>