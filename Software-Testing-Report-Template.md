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
      method: '',
      acceptanceCriteria: '',
      results: [ '', '', '', '', '', '', '' ], // each entry should be either "PASS" or "FAIL"
    }
  ],
  startDate: moment().format("YYYY-MM-DD"),
  endDate: moment().format("YYYY-MM-DD"),
  notes: ''
}
```