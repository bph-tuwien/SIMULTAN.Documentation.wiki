There is a tool to update all the version numbers in the write unit tests with a python script.
This is useful after you updated the version DXF version number and need to update the tests.

You need to have python3 installed.

1. Open a console in the Tools folder (`Shift+Rightclick -> Open Powershell here`)
2. Execute `python upgrade_write_tests.py [version]` (replace `[version]` with your version number)
3. Run the unit tests to check which still fail
