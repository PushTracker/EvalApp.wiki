```js
{
  testerName: '',
  number: '',
  requirements: [ ], // SRS codes
  revision: 'A',
  description: '',
  testLevel: '', // should be a) "Software Entry", b) "External Software Interface", or c) "System"
  tests: [
    {
      name: '',
      preconditions: '',  // a string describing the setup of the test
      methods: [ ], // a list of strings describing each step of the method
      acceptanceCriteria: [ ], // a list of strings describing the result of each method above
      results: [ '', '', '', '', '', '', '' ], // each entry should be either "PASS" or "FAIL"
    }
  ],
  startDate: moment().format("YYYY-MM-DD"),
  endDate: moment().format("YYYY-MM-DD"),
  notes: ''
}
```