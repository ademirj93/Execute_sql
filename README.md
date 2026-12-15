# Rails Execute SQL

Execute SQL inside Rails console, or app itself.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Overview

Execute SQL with the `execute_sql` helper inside your Rails apps, directly in `rails console`.

Some pieces of code were taken from another gem by the same author: https://github.com/igorkasyanchuk/rails_db.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'execute_sql'
```

And then execute:
```bash
$ bundle
```

## Usage

<img src="https://github.com/igorkasyanchuk/execute_sql/blob/master/docs/sample_execute_sql.png?raw=true" width="60%" />

Add this gem into your Gemfile, then call it directly in `rails console`:

```ruby
execute_sql "select count(*) from users where age > 50"

# see below for additional options.
```

Or use it in your models, controllers, or other parts of the app:

```ruby
ExecuteSQL.run "select count(*) from users where age > 50"

# or with different mode
# default mode: :print

# return array of HashWithIndifferentAccess objects
# please remember that arrays can be manipulated with Enumerable methods, but this is *not* a chainable ARel relation
ExecuteSQL.run "select * from users where age > 50", mode: :array

# return array of User objects
ExecuteSQL.run "select * from users where age > 50", mode: :array, klass: User

# return single value
ExecuteSQL.run "select count(*) from users where age > 50", mode: :single

# return array of results
ExecuteSQL.run "select * from users where age > 50", mode: :raw

# just execute and return nil
ExecuteSQL.run "truncate table users", mode: :none
```

Sample in a controller:

```ruby
class HomeController < ApplicationController
  def index
    @users = ExecuteSql.run "select * from users", mode: :raw
  end
end
```

### Options and modes

In the Rails console, use the helper: `execute_sql "some SQL"`.

Elsewhere, call `ExecuteSql.run "some SQL"` or `ExecuteSQL.run "some SQL"`.

## Contributing

You are welcome to contribute.

Planned work:

- import SQL files
- travis CI
- verify with older rails
- more specs

Thanks to @pjforde1978 for contributing.

## License

MIT. See [LICENSE](LICENSE).
