**This is a feature currently in development. The documentation below is for developers working on this feature.**

App sharing features creating a new app from a prebuilt app. In order to provide this feature, we need to prebuild an app in a subdirectory of the dashboard so this can be copied to the user's home directory.

To do this, run the command below in the dashboard directory (change `OOD_PORTAL` to match the portal this dashboard is setup for):

```sh
OOD_APP=my_app OOD_PORTAL=ondemand scl enable rh-ruby22 nodejs010 -- /bin/bash <(cat <<\EOF
  dir=$(mktemp -d) &&
  cd ${dir} &&
  gem install -N -i . rails -v '~> 4.2' &&
  GEM_HOME=${PWD} bin/rails new ${OLDPWD}/vendor/${OOD_APP} \
    -m https://raw.githubusercontent.com/AweSim-OSC/rails-application-template/master/awesim.rb \
    --skip-turbolinks \
    --skip-bundle \
    --skip-spring &&
  rm -fr ${dir}
EOF
)
```
