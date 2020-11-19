POST (create an event)    _Note: the oxa_dev cookie here is for Steve, generating my user_uuid_
```
curl --location --request POST 'http://localhost:3000/api/v0/events' \
--header 'Content-Type: application/json' \
--header 'Cookie: oxdid=6a814ffb-d650-4ad7-89e8-bc13ecfd3e35; oxa_dev=eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIn0..ACaUswG4lzjDTDAK.TSwBDxQOGTKGzK3hH6h6hpcv_5tfc5-AA759BQ_FfIQlMRBV28_Bf0gGg2jixdh2BTUi01w0yLRwwjwmibvEOYDPZekXduhnAJN4Vs79sH8SkL-tjcVsHpTmShllumTRgLfVXdw1D7wyQ4kWtEbQocACuM54H96QmOpcuw9UBG6gaiYsqzhm6AqFoxsV2hmPppAlR5snJZKi4qAKrFDxqT5S0mz1RdzXuyN1mTuX-CWIbjf6bUI3sxDED32U4b6_i2WHrJTVbfh5gae0v-yOSl5M0SLCi7FeNJrdu10GwictBXyydvvU8-vGb55xoGMNG7TLn4NUM5IIH9uGYCiZM9qd8Yy2_c_se99JE6khA9YsScTWa4H5b2OyZzr7ZsB_FbF3f6ASu1OhMOuMozuIc9DUuUS5dMkRigYDsc2RXD32qvBu_7o0Bmh83Yppg7TG8C-DlFOgLcEjueVBXqg8kG0v7NB2YDXBgfy64xj8gLZQ2wKApeTZ1jwAY4m-bUUJ7vFFE8DX0ozVCk5qaniZOGvoJO2uFycAnLdy6vKAp2krxlOzStRbpA8Wap-gEH1ULII1AjgAwMvXctme-jIrVg0huPXaWHHvuZsj4RhPejrpXAfgQyJz7d5mbT2YTzpRAop3ebSifpWDAQB3Xhvsqm2VL6aMDD__3RtxPZEdQKLupluAexb50-3j1wETql3D7J5Zjhv5bTk5E0pK-DTuSi_1GWMU0MTtRq8thq-bGETL8yaTImZ8m70507DybjNTnJex433IN26AtMWnLNDBAQYFHZbDna46DZxXQnpiEuWLjQlXbfEwdJ42B13A5DWvmBb6I9few2Isy_H7bp2_UeslspiokE0KkHpiX1hhWAa5oVMmvaNbFEqLlFWItryq2ts6zPtz2STNnFLilJSisnO-9uD6dWiWf2nIBCAgeosg6Dq1j2j4y2H_gPiJEZ-iUdu5kUvlrU4DO5W-1VmKdajuHjIJvYHL8EqLIVM55L-I5Yx383eMjJJJR5WDlAUr5WxRXqwQ_guW58FGZs8IzqnVoIlaQaQXGndxVtrz_3Wlz_7L0JgJM-dfTLvMeCyULZtC9xMrhi_nzc_Ob_1TkEDsiCcNL4QRAThp0e5VOPXtAbthIKn7oouJVYdwHUmE9bbVZTzsh5Qw0XQ2SB2vO-3_dsJF-kEe9BGjNqEFL_nVAunbEush-sz0ycO-9GcfFtbsEkGWugsiFDGbQtUNU9wNzOSY9aAo3qzND_43.AwLFMGd-MQRl4ECHGFk7-w' \
--data-raw '{
  "events": [
    {
       "data" : {
        "app": "green cows",
        "target": "study_guides",
        "context": "bookuuid",
        "flavor": "full-screen-v2",
        "medium": "in-app",
        "client_clock_occurred_at": "2020-10-06T18:14:22Z",
        "client_clock_sent_at": "2020-10-06T18:24:22Z",
        "type": "org.openstax.ec.nudged_v1",
        "session_uuid": "some uuid",
        "session_order": 1
       }
    }
  ]
}'
```