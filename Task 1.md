# Simple Calculator Application Test Cases

| Test Case ID | Test Description | Preconditions | Test Steps | Expected Result |
|---------------|------------------|---------------|------------|-----------------|
| TC_01 | Verify addition of two positive numbers | Calculator is open | Enter `5`, press `+`, enter `3`, press `=` | Displays `8` |
| TC_02 | Verify subtraction of two positive numbers | Calculator is open | Enter `10`, press `-`, enter `4`, press `=` | Displays `6` |
| TC_03 | Verify multiplication of two positive numbers | Calculator is open | Enter `7`, press `×`, enter `5`, press `=` | Displays `35` |
| TC_04 | Verify division of two positive numbers | Calculator is open | Enter `20`, press `÷`, enter `4`, press `=` | Displays `5` |
| TC_05 | Verify addition of decimal numbers | Calculator is open | Enter `5.5`, press `+`, enter `2.3`, press `=` | Displays `7.8` |
| TC_06 | Verify addition of negative numbers | Calculator is open | Enter `-4`, press `+`, enter `6`, press `=` | Displays `2` |
| TC_07 | Verify multiplication by zero | Calculator is open | Enter `8`, press `×`, enter `0`, press `=` | Displays `0` |
| TC_08 | Verify division by zero | Calculator is open | Enter `10`, press `÷`, enter `0`, press `=` | Displays `Infinity` |
| TC_09 | Verify sequential calculation | Calculator is open | Enter `2 + 3 × 4`, press `=` | Displays `20` |
| TC_10 | Verify subtraction resulting in a negative number | Calculator is open | Enter `3`, press `-`, enter `8`, press `=` | Displays `-5` |
| TC_11 | Verify multiplication of decimal numbers | Calculator is open | Enter `2.5`, press `×`, enter `4`, press `=` | Displays `10` |
| TC_12 | Verify division resulting in a decimal | Calculator is open | Enter `7`, press `÷`, enter `2`, press `=` | Displays `3.5` |
| TC_13 | Verify addition with zero | Calculator is open | Enter `0`, press `+`, enter `8`, press `=` | Displays `8` |
| TC_14 | Verify subtraction with zero | Calculator is open | Enter `8`, press `-`, enter `0`, press `=` | Displays `8` |
| TC_15 | Verify multiplication with one | Calculator is open | Enter `9`, press `×`, enter `1`, press `=` | Displays `9` |
| TC_16 | Verify division by one | Calculator is open | Enter `15`, press `÷`, enter `1`, press `=` | Displays `15` |
| TC_17 | Verify zero divided by a number | Calculator is open | Enter `0`, press `÷`, enter `5`, press `=` | Displays `0` |
| TC_18 | Verify multiple additions | Calculator is open | Enter `2 + 3 + 4`, press `=` | Displays `9` |
| TC_19 | Verify multiple subtractions | Calculator is open | Enter `20 - 5 - 3`, press `=` | Displays `12` |
| TC_20 | Verify multiple multiplications | Calculator is open | Enter `2 × 3 × 4`, press `=` | Displays `24` |
| TC_21 | Verify multiple divisions | Calculator is open | Enter `100 ÷ 2 ÷ 5`, press `=` | Displays `10` |
| TC_22 | Verify large number multiplication | Calculator is open | Enter `999999 × 999999`, press `=` | Displays the correct result |
| TC_23 | Verify decimal multiplication by zero | Calculator is open | Enter `5.5`, press `×`, enter `0`, press `=` | Displays `0` |
| TC_24 | Verify decimal subtraction | Calculator is open | Enter `8.5`, press `-`, enter `2.5`, press `=` | Displays `6` |
| TC_25 | Verify decimal division | Calculator is open | Enter `5.5`, press `÷`, enter `2`, press `=` | Displays `2.75` |
| TC_26 | Verify leading zeros | Calculator is open | Enter `0005`, press `+`, enter `2`, press `=` | Displays `7` |
| TC_27 | Verify Clear button | Calculator is open | Enter `123`, press `C` | Display is cleared |
| TC_28 | Verify Backspace button (if available) | Calculator is open | Enter `123`, press Backspace | Display changes to `12` |
| TC_29 | Verify equals button without input | Calculator is open | Press `=` | No error occurs |
| TC_30 | Verify operator before number | Calculator is open | Press `+`, then enter `5` | Calculator handles input correctly |
| TC_31 | Verify repeated equals button | Calculator is open | Enter `5 + 5`, press `=`, press `=` again | Calculator behaves consistently |
| TC_32 | Verify calculation after previous result | Calculator is open | Enter `5 + 5 =`, then `× 2 =` | Displays `20` |
| TC_33 | Verify consecutive operators | Calculator is open | Enter `5 + + 3`, press `=` | Invalid sequence is handled |
| TC_34 | Verify multiple decimal points | Calculator is open | Enter `5..5`, press `+`, enter `2`, press `=` | Invalid input is handled |
| TC_35 | Verify mouse input | Calculator is open | Click buttons for `6 × 3 =` | Displays `18` |
| TC_36 | Verify display updates correctly | Calculator is open | Press `1`, `2`, `3` | Display shows `123` |
| TC_37 | Verify calculator after refresh | Calculator is open | Perform a calculation, refresh the page | Calculator resets |
| TC_38 | Verify rapid button clicks | Calculator is open | Click number buttons quickly | Calculator remains responsive |
| TC_39 | Verify empty calculation after Clear | Calculator is open | Press `C`, then press `=` | No error occurs |