# Storyboard
An app for creating Choose Your Own Adventure stories

## Local Development

<details>
  <summary>With Docker</summary>

  ```bash
  cp config/database.yml.example-docker config/database.yml

  touch config/master.key
  # This is a gitignored file which acts as the key to the encrypted/commited `config/credentials.yml` file.
  # Copy/paste the password into the new config file:
  # https://viget.1password.com/vaults/all/allitems/546kllhiv5ehtdsn2rhvt4q56y
  ```

  ### Build / Run
  If you're building the docker containers for the first time, or if you know a dependency has been added (eg: ruby gem / node package), run this:
  ```bash
  docker compose build
  ```

  Once the containers have been built, starting the app is just:
  ```bash
  docker compose up --remove-orphans

  # And a shortcut for rebuilding containers while spinning them up at the same time:
  docker compose up --build --remove-orphans
  ```

  ### Seeding the database
  ```bash
  docker compose run --rm app bundle exec rake db:migrate
  docker compose run --rm app bundle exec rake db:seed
  ```

  ### Running tests
  ```bash
  # Set up the test database
  docker compose run --rm -e RAILS_ENV=test app bundle exec rake db:create db:migrate

  # Run Ruby specs
  docker compose run --rm app bundle exec rspec

  # Run JS/frontend tests (Vitest)
  docker compose run --rm app yarn test

  # JS tests with coverage (writes coverage-js/)
  docker compose run --rm app yarn test:coverage
  ```
</details>

<details>
  <summary>Running Locally</summary>

  ### Tooling and Dependencies
  - If you have `asdf` installed, `.tool-versions` is set up for Ruby, Node, and Yarn versions.
  - PostgreSQL
    - version 14.x (Docker Compose uses `postgres:14.12-alpine`)
    - can be installed with homebrew


  ### Configuration
  ```bash
  cp config/database.yml.example config/database.yml

  touch config/master.key
  # This is a gitignored file which acts as the key to the encrypted/commited `config/credentials.yml` file.
  # Copy/paste the password into the new config file:
  # https://viget.1password.com/vaults/all/allitems/546kllhiv5ehtdsn2rhvt4q56y
  ```

  ### Application Dependencies
  If you don't have Bundler installed for Ruby:
  ```bash
  gem install bundler -v 4.0.22
  ```

  Install dependencies:
  ```bash
  # Install Ruby gems:
  bundle install

  # Install JS packages:
  yarn install
  ```

  ### Set up database
  ```bash
  rake db:create db:migrate db:seed
  ```

  ### Run the application
  ```bash
  ./bin/rails s
  ```

  If you're updating CSS or JS, start Vite to enable hot reloading:
  ```bash
  ./bin/vite dev
  ```

  Then open [http://localhost:3000](http://localhost:3000) with your favorite internet browser.

  ### Run the test suite
  ```bash
  # Ruby
  bundle exec rspec

  # JS/frontend (Vitest)
  yarn test

  # Watch mode
  yarn test:watch

  # JS tests with coverage (writes coverage-js/)
  yarn test:coverage
  ```
</details>

## Security audits

Audit gems for known security vulnerabilities with:

```sh
bin/bundler-audit check --update

# With Docker:
docker compose run --rm app bin/bundler-audit check --update
```

Audits also run on each push and weekly in GitHub Actions. Application-specific exceptions can be documented in `config/bundler-audit.yml`.

## Deployment

Capistrano 3.20 (Ruby 4 compatible). From this machine:

```sh
bundle exec cap production deploy
```

#### Captcha information
The captcha is configured at https://www.google.com/recaptcha/admin under the account `apps@viget.com`.

Account details for that shared app account are available [in 1Password](https://start.1password.com/open/i?a=AMZ7SJK7R5ELTBZKA4GUYTUUDM&v=maxyfxamkf65q6flnyqzyixhgi&i=4yowbbfk7hool3oh4a6ur3w7iu&h=viget.1password.com).

## Contributing
- We're using a "rebase and merge" workflow for a linear commit history.
