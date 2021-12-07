Request FastoCloud license key
==================
### For request key please use this command (request_license_key executable from [pyfastogt](https://gitlab.com/fastogt/pyfastogt) module):
`request_fastogt_license_key --email <your email for verification> --license_key $(license_gen) --project <fastocloud|fastocloud_pro|fastocloud_pro_ml|fastocloud_load_balance|fastocloud_epg>`
### Example for docker:
`docker exec -u root fastocloud_pro request_fastogt_license_key --email test@test.com --license_key $(license_gen --machine-id) --project fastocloud_pro`
### Responce should be hexed 97 chars value:
`000e4eb3ea0000e4eb3ea900004eb3ea920170eb3ea92500b0b3ea925703703ea925720c60ea92572a4433a92572a440`