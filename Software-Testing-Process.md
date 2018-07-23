This document describes the software testing process for the Smart Evaluation App.

## Requirements

You will need to install [github-automation](https://github.com/max-mobility/github-automation):

```bash
npm install -g github-automation
```

## Usage

### Performing a test and saving it
```bash
# to make a new test report
run_test
```

### Turning the saved test data into a report document
```bash
# turns the data saved in ./reports into a valid report file
gen_report_doc path/to/reports
```