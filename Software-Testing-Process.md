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

## Example Test Report

<table>
		  <tbody><tr>
			<th>Field</th>
			<th colspan="10">Description</th>
		  </tr>
		  <tr>
			<td>Requirement IDs</td>
			<td colspan="10">
			  <ul class="requirements-list">
			  <li class="requirements">SEA-SRS-1-A: Pairing to the PushTracker</li>
			  <li class="requirements">SEA-SRS-2-A: Connectivity to the PushTracker</li>
			  <li class="requirements">SEA-SRS-3-A: Data Transmission with the PushTracker</li>
			  <li class="requirements">SEA-SRS-4-A: Connectivity to the SmartDrive</li>
			  <li class="requirements">SEA-SRS-5-A: Data Transmission with the SmartDrive</li>
			  </ul>
			</td>
		  </tr>
		  <tr>
			<td>Revision</td>
			<td colspan="10">A</td>
		  </tr>
		  <tr>
			<td>Description</td>
			<td colspan="10">App should support bluetooth communications with both PushTracker and SmartDrive.</td>
		  </tr>
		  <tr>
			<td>Test Level</td>
			<td colspan="10">System</td>
		  </tr>
		  <tr>
			<td rowspan="2">Method</td>
			<td colspan="3">Test 1</td>
			<td colspan="7">
			  The app should be running and opened to the OTA page.
			  <ul class="methods-list">
			  <li class="method">Press the 'Refresh Device List' button.</li>
			  <li class="method">Press the 'Begin Updates' button.</li>
			  <li class="method">Press the 'Force' button.</li>
			  <li class="method">Press the 'Cancel' button.</li>
			  </ul>
			</td>
		  </tr>
		  <tr>
			<td colspan="3">Test 2</td>
			<td colspan="7">
			  The app should be running and opened to the OTA page. A PushTracker running version 1.5 should be present and turned on.
			  <ul class="methods-list">
			  <li class="method">On the PushTracker, begin pairing with the App.</li>
			  <li class="method">Tell the PushTracker to connec to the app - then press the 'Refresh Device List' button on the app.</li>
			  <li class="method">Press the 'Begin Updates' button.</li>
			  <li class="method">Press the 'Start' button (and then the 'Force' button if it shows).</li>
			  <li class="method">Press the 'Cancel' button.</li>
			  </ul>
			</td>
		  </tr>
		  <tr>
			<td rowspan="2">Acceptance Criteria</td>
			<td colspan="3">Test 1</td>
			<td colspan="7">
			  <ul class="acceptance-criteria-list">
			  <li class="acceptance-criteria">After the 'Searching for Devices' dialog, the SmartDrive should show up as an item in the list.</li>
			  <li class="acceptance-criteria">The app should show 'Awaiting versions' as the OTA status - within 1 minute the app should show the versions of the SmartDrive BLE and MCU.</li>
			  <li class="acceptance-criteria">The SmartDrive should reboot and OTA should begin.</li>
			  <li class="acceptance-criteria">The SmartDrive should reboot and OTA should stop.</li>
			  </ul>
			</td>
		  </tr>
		  <tr>
			<td colspan="3">Test 2</td>
			<td colspan="7">
			  <ul class="acceptance-criteria-list">
			  <li class="acceptance-criteria">The PushTracker should show pairing success - optionally after the user agrees to the pairing prompt on the phone.</li>
			  <li class="acceptance-criteria">The PushTracker should show up in the OTA device list.</li>
			  <li class="acceptance-criteria">The 'Start' button should display underneath the PushTracker.</li>
			  <li class="acceptance-criteria">The app should display 'Updating' underneath the PushTracker and the PushTracker should show the OTA status.</li>
			  <li class="acceptance-criteria">The PushTracker should reboot.</li>
			  </ul>
			</td>
		  </tr>
		  <tr>
			<td>Start / End Dates</td>
			<td colspan="5">2018-07-23</td>
			<td colspan="5">2018-07-23</td>
		  </tr>
		  <tr>
			<td>Tester Name</td>
			<td colspan="10">William Emfinger</td>
		  </tr>
		  <tr>
			<td rowspan="4" colspan="1">Output</td>
			<td rowspan="2" colspan="2"></td>
			<td colspan="7">Sample quantity and test result</td>
			<td rowspan="2" colspan="1">Pass/Fail</td>
		  </tr>
		  <tr>
			<td>#1</td>
			<td>#2</td>
			<td>#3</td>
			<td>#4</td>
			<td>#5</td>
			<td>#6</td>
			<td>#7</td>
		  </tr>
		  <tr>
			<td colspan="2">Test 1</td>
			<td style="color: green">PASS</td>
			<td style="color: green">PASS</td>
			<td style="color: green">PASS</td>
			<td style="color: gray">SKIP</td>
			<td style="color: gray">SKIP</td>
			<td style="color: gray">SKIP</td>
			<td style="color: gray">SKIP</td>
			<td style="color: green">PASS</td>
		  </tr>
		  <tr>
			<td colspan="2">Test 2</td>
			<td style="color: green">PASS</td>
			<td style="color: green">PASS</td>
			<td style="color: green">PASS</td>
			<td style="color: gray">SKIP</td>
			<td style="color: gray">SKIP</td>
			<td style="color: gray">SKIP</td>
			<td style="color: gray">SKIP</td>
			<td style="color: green">PASS</td>
		  </tr>
		  <tr>
		  </tr>
		  <tr>
			<td>Results</td>
			<td colspan="10" style="color: green">PASS</td>
		  </tr>
		  <tr>
			<td>Notes</td>
			<td colspan="10"></td>
		  </tr>
		</tbody></table>