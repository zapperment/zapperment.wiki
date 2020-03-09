The Zapperment code repository is organized in various Yarn workspace packages.
One of these packages, `model-test-utils`, contains a set of command line
utilities that you can use to test the machine learning algorithms that
Zapperment uses to remix compositions.

This allows developers to optimize the ML algorithms in a controlled environment
with fixed testing data instead of having to create test data themselves and run
the whole Zapperment software for testing.

# Contents

<details><summary>show</summary>

- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
  - [ZAPPERMENT_DATABASE_URL](#zapperment_database_url)
- [Reference Data Tags](#reference-data-tags)
- [Test Utility Script `export_data`](#test-utility-script-export_data)
  - [Exporting to a File](#exporting-to-a-file)
- [Test Utility Script `run_test`](#test-utility-script-run_test)
- [Data Selection Expressions](#data-selection-expressions)

</details>

# Prerequisites

Make sure you have the following installed on your computer:

- [Node.js](https://nodejs.org/) must be at least version 13.2.0
- [Yarn](https://yarnpkg.com/) package manager at least version 1.17.0
- [Git](https://git-scm.com) (source code manager) at least version 2.22.0

# Configuration

After checking out the code repository from GitHub, you need to create a `.env`
file. This is used for configuring the test scripts. The easiest way to create
the `.env` file is to make a copy of the file `.env.example` (located in the
directory `packages/model-test-utils`) and edit it.

## ZAPPERMENT_DATABASE_URL

In the `.env` file, the variable `ZAPPERMENT_DATABASE_URL` is used to determine
which database should be used for running the tests. You need to set this to the
MongoDB Atlas cluster running in the cloud.

Because this URL contains secret information, the value is not included in the
`.env` file. Ask one of the other Zapperment developers for the URL.

# Reference Data Tags

The MongoDB database in the cloud contains a set of reference that has been
tagged to make it easy to select data for training a neural network and running
it.

The following tags are available:

- `reference` – the complete set of reference data
- Tags for selecting data created on specific compositions:
  - `bef` – Brief Erasure Failure (Ableton Live)
  - `ft` – Fuzzy Tendrils (Reason)
  - `hia` – Hamburg in Autumn (Reason)
  - `rttm` – Rex to the Max (Reason)
- Tags that split the reference data in multiple partitions, with an equal
  distribution of scene quality:
  - `ref1` – reference data set 1
  - `ref2` – reference data set 2
- Tags that mark reference data of a specific scene quality (calculated by
  subtracting boos from claps):
  - `vbad` – very bad – the quality is less than -15
  - `bad` – bad (but not very) – the quality is between -5 and -15
  - `ambiv` – ambivalent (medium quality) – the quality is between -4 and +4
  - `good` – good (but not very) – the quality is between +5 and +15
  - `vgood` – very good – the quality is more than +15

# Test Utility Script `export_data`

This test script allows you to export the data in the database in CSV format.

By default, it will print _all_ data in the database.

To select only specific data, specify one or more tags or IDs using the
`--select` option. This option accepts a data selection expression, refer to the
section [Data Selection Expressions](#data-selection-expressions) below to find
out how this works.

💡 **Examples**

Print all data items with tag `reference` to the console in CSV format:

```
yarn export_data --select reference
```

## Exporting to a File

The `export_data` script prints its output to the console. If you want to store
it in a file, you can direct its output using the `>` command line operator.

There is one caveat about this: Do not use `yarn` to run the script in this
case, run it by specifying the path to the script directly.

💡 **Examples**

Write all data in the database to a file `data.csv`:

```
scripts/export_data > data.csv
```

# Test Utility Script `run_test`

This test script trains a Brain.js neural network with some specified data and
runs it against a specified data item.

To select the training data, specify a
[data selection expression](#data-selection-expressions) using the
`--select-training` option.

To specify the data item to run against, specify a
[data selection expression](#data-selection-expressions) using the
`--select-input` option.

💡 **Examples**

Train a neural network with reference data partition 1 and run it with reference
data partition 2:

```
yarn run_test --select-training ref1 --select-input ref2
```

Train a neural network with the whole reference data set (tag `reference`),
except for one item with ID 1583060260481. Run it with input item with
ID 1583060260481.

```
yarn run_test --select-training 'reference&&!1583060260481' --select-input 1583060260481
```

# Data Selection Expressions

Most model test utility scripts allow you to specify which data to work with
using data selection expressions. These are boolean expressions built out of
tags, IDs, operators and parentheses.

- **Tags** – specify a tag as a lower-case string to select a group of data (see
  section [Reference Data Tags](#reference-data-tags))
- **IDs** – specify the ID of a database entry as an integer number (hint: you
  can list database entries by using the test script
  [export_data](#test-utility-script-export_data))
- **“And”** – use the operator `&&` to combine arguments to select data that
  matches all of the specified arguments (example: `ref1&&bad`)
- **“Or”** – use the operator `||` to combine arguments to select data that
  matches at least one of the specified arguments (example: `good||vgood`)
- **“Not”** – use the operator `!` to negate an argument and select data that
  does not match the specified argument (example: `!vbad`)
- **Parentheses** – use parentheses (`()`) to group expressions (example:
  `(good||vgood)&&(ref1||ref2)`)

⚠️ **Caveat:** Use Single Quotes

If your expression is not just one simple tag or ID, you need to wrap the expression
in single quotes, otherwise you will get an error

💡 **Examples**

Print data item with ID `1583653692169`:

```
yarn export_data --select 1583653692169
```

Print all reference data, except those tagged with `vbad`:

```
yarn export_data --select 'reference&&!vbad'
```

Print all data tagged with `good` or `bad`:

```
yarn export_data --select 'good||bad'
```

Print data tagged with `good` or `vgood`, and also tagged with `ref1` or `ref2`:

```
yarn export_data --select '(good||vgood)&&(ref1||ref2)'
```
