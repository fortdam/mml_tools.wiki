## Prerequisite
* Install the Matlab 2013 (or later)
* Download the code in /toolbox and /standard to your PC. 
* Launch Matlab, add the folders to the path.

## Usage
Check the code / comment for more details of in/out parameters

### Raw Picture Read
` data = read_qualcomm_raw(file_path, width, height, format);`

Read the raw data and save it into a data array
### Show Raw Picture
` show_raw_pic(data, pattern)`

Display the raw picture which is returned from "read_qualcomm_raw()"

### PD extraction & compensation
` [left, right, comp_raw] = raw_pd_extract(raw_image, pd_pattern)`

To extract the two PD image and compensate the original picture with nearest pixels

### MCC test
` test_mcc(in_file, out_file)`

Test the mcc diff and generate the report

`test_mcc_gui(num)`

A GUI version to test mcc diff and generate report

### OECF test
` test_oecf(in_file, out_file)`

Test the oecf(tone curve) and generate the report

` test_oecf_gui()`

The GUI version to test oecf(tone curve) and generate the report