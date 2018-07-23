This document describes the software testing process for the Smart Evaluation App.

## Requirements

You will need to install [github-automation](https://github.com/max-mobility/github-automation):

```bash
cd ~
git clone https://github.com/max-mobility/github-automation
cd github-automation
sudo npm install -g
```

## Usage

There are two operations when testing:

1. Performing a single test
2. Generating the Software V&V Document from the Tests that have been run.

### Performing a test and saving it
```bash
cd ~/evalapp/maxmobility
perform_test
# this will walk you through the process of testing
# when this is done a new test report will be saved (as JSON) in ./reports
# you will need to add and commit this file
git add reports
git commit -m '${Your Commit message here}'
git push
```

### Turning the saved test data into a report document
```bash
# turns the data saved in ./reports into a valid report file
gen_report_doc
```