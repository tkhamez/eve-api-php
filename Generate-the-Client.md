# Generate the Client

- Set the date for commit messages:
  ```shell
  export GENERATED_DATE=`date +"%Y-%m-%d"`
  ```

- Get the generator, check releases here https://github.com/OpenAPITools/openapi-generator/releases:
  ```shell
  export GENERATOR_VERSION=7.29.0
  GENERATOR_FILE="openapi-generator-cli-$GENERATOR_VERSION.jar"
  if [ ! -f "$GENERATOR_FILE" ]; then
    wget "https://repo1.maven.org/maven2/org/openapitools/openapi-generator-cli/$GENERATOR_VERSION/$GENERATOR_FILE"
  fi
  ```

- Get the OpenAPI definition file from https://developers.eveonline.com/api-explorer, adjust the 
  compatibility date if necessary:
  ```shell
  export COMPATIBILITY_DATE=2026-11-19
  #wget https://esi.evetech.net/meta/openapi.yaml?compatibility_date=$COMPATIBILITY_DATE -O openapi.yaml
  wget https://esi.evetech.net/meta/openapi-3.0.yaml?compatibility_date=$COMPATIBILITY_DATE -O openapi.yaml
  ```

- Apply the [compatibility date patch](patches/01-x-compatibility-date-definition.patch) to `openapi.yaml`:
  ```shell
  #git apply patches/01-x-compatibility-date-definition-3.0.patch
  git apply patches/01-x-compatibility-date-definition-3.0.patch
  ```

- Commit `openapi.yaml`:
  ```shell
  #git commit openapi.yaml -m "Update openapi.yaml (version 3.0) on $GENERATED_DATE with the compatibility date $COMPATIBILITY_DATE (no patch)."
  git commit openapi.yaml -m "Update openapi.yaml (version 3.0) on $GENERATED_DATE with the compatibility date $COMPATIBILITY_DATE (with patch)."
  ```

- Delete the directories `lib` and `docs`:
  ```shell
  rm -R lib docs
  ```

- Generate the client:
  ```shell
  java -jar $GENERATOR_FILE generate -i openapi.yaml -g php -c openapi-config.json
  ```

- Revert changes in `.gitignore`:
  ```shell
  git checkout .gitignore
  ```

- Check `composer.json`, usually all changes can be reverted.

- In `.openapi-generator/FILES`, delete all new lines that begin with `test/`.

- In `README.md`, undo all changes above `## Getting Started` and increase the version for
  `tkhamez/eve-api`.

- Commit the client:
  ```shell
  git add .
  git commit -a -m "Generated from the patched definition file dated $GENERATED_DATE (version 3.0) for the compatibility date $COMPATIBILITY_DATE using OpenAPI Generator $GENERATOR_VERSION."
  ```

- Update `CHANGELOG.md` if necessary.
