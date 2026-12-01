# Using the TS analyser

1. Copy `ts_parser.py` into the same folder as your raw stream recordings, for example `/media/hdd`.
2. Run it with the name of the recording:

   ```
   python /media/hdd/ts_parser.py london_dvbt_490MHZ.ts
   ```

3. The results are shown on screen and saved next to the recording, as `london_dvbt_490MHZ_nit.txt`.

## Examples

Recording in another folder (full path). The results are saved in `/media/usb`, next to the recording:

```
python /media/hdd/ts_parser.py /media/usb/london_dvbt_490MHZ.ts
```

Choose your own output name (saved next to the recording):

```
python /media/hdd/ts_parser.py london_dvbt_490MHZ.ts uk_t2_results.txt
```

Choose a different folder for the output (full path):

```
python /media/hdd/ts_parser.py london_dvbt_490MHZ.ts /tmp/uk_t2_results.txt
```
