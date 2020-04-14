# Shot Core TODO

## NOW

### CORE
- [x] Leading 0s in filename
  - e.g.: `scene_003_shot_0001_take_003_id_af294d-STREAM.mp4` (999 scenes, 9,999 shots, 999 takes)
- [x] Takes should have a UUID instead of incremental ID
- [ ] Slater should advance to next take if remotely recorded
- [ ] Option to copy take files to NAS URL
- [ ] Better Error handling for copying files
- [x] Make default ZCAM_URL=http://10.98.33.1
- [x] Do not require port in ZCAM_URL=http://10.98.33.1:80
- [x] Bug with port 3000 already in use

### UI

- [ ] Takes Per Scene view
- [ ] Take Detail view
- [ ] The information on takes should be expanded
- [ ] Shot Detail view
- [ ] Schedule should show which shots already have takes
  - by a color like basically crossed out

## FUTURE

- Custom ZCAM Firmware to support MD5 Hash or https://cyan4973.github.io/xxHash
