# Lerna basic commands

- install packages listed in all packages.json: `lerna bootstrap`
- install npm package in all subRepo: `lerna add packageName --dev`
- install npm package in specific subRepo: `lerna add packageName --scope MySubRepo --dev`

# Deployment to heroku

## Manual deployment of lerna package

- From root lerna project, run `git subtree push --prefix packages/api heroku master`

## Auto deployment of lerna package

- Use subdir-heroku-buildpack (https://github.com/timanovsky/subdir-heroku-buildpack, https://stackoverflow.com/questions/39197334/automated-heroku-deploy-from-subfolder/53221996#53221996)
