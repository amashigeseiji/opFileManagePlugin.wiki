Welcome to the opFileManagePlugin wiki!

## How to install
<pre>
$ php symfony opPlugin:install opFileManagePlugin -r 0.8.5.1
$ php symfony openpne:migrate --target=opFileManagePlugin
</pre>
manual install
<pre>
$ cd $openpne_dir/plugins
$ git clone https://github.com/amashigeseiji/opFileManagePlugin.git
$ cd opFileManagePlugin
$ git checkout 0.8.5.1
$ cd ../../
$ mysql -uroot $dbname -p -e "INSERT INTO sns_config (name, value) VALUES ('opFileManagePlugin_needs_data_load', '1');"
$ php symfony openpne:migrate --target=opFileManagedPlugin
$ php symfony plugin:publish-assets
</pre>

## How to use
管理画面>プラグイン設定>opFileManagePluginの設定画面からプライベートフォルダ・コミュニティフォルダを利用するかどうか選択できます。
コミュニティで共有したい場合は Use community directory の Use にチェックを入れて保存してください。