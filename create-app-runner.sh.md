`script="
export APP_CONFIG_PATH=`pwd`
node server.js"`

`echo $script > run-app
chmod +x run-app`

`echo run-app >> .git/info/exclude`