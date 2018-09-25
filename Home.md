```json

unlocked >>> suggest_brain_key
suggest_brain_key
{
  "brain_priv_key": "TRUMPH BATIKER BAUCKIE TUFTER ZEBU MAO ASTA MISNAME FRESHLY EINKORN SIMBIL PIANOLA SNAKILY CLODDER REJUDGE PENK",
  "wif_priv_key": "5K2zDQA7b99sLYzVS3FsUbRXoJQ92C8Uk3norPB5Qt4s3wEmrDt",
  "pub_key": "DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz"
}







register_account gamma DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz  nathan nathan 0 true



unlocked >>> register_account gamma DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz  nathan nathan 0 true
register_account gamma DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz  nathan nathan 0 true
{
  "ref_block_num": 485,
  "ref_block_prefix": 2629009589,
  "expiration": "2018-09-25T02:26:10",
  "operations": [[
      5,{
        "fee": {
          "amount": 200014062,
          "asset_id": "1.3.0"
        },
        "registrar": "1.2.17",
        "referrer": "1.2.17",
        "referrer_percent": 0,
        "name": "gamma",
        "owner": {
          "weight_threshold": 1,
          "account_auths": [],
          "key_auths": [[
              "DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz",
              1
            ]
          ],
          "address_auths": []
        },
        "active": {
          "weight_threshold": 1,
          "account_auths": [],
          "key_auths": [[
              "DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz",
              1
            ]
          ],
          "address_auths": []
        },
        "options": {
          "memo_key": "DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz",
          "voting_account": "1.2.5",
          "num_witness": 0,
          "num_committee": 0,
          "votes": [],
          "extensions": []
        },
        "extensions": {}
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "1f3fec1f638239aba1df014e220ec89d33267e7c6adbe3ea8a34adfe8d72fc2c41609505ce74ed575ece082380dd6c754fd834bab43d67e4b4705c61f9ba422c8f"
  ]
}
unlocked >>>






transfer nathan gamma 150000 DANG "cash here" true


unlocked >>> transfer nathan gamma 150000 DANG "cash here" true
transfer nathan gamma 150000 DANG "cash here" true
{
  "ref_block_num": 552,
  "ref_block_prefix": 1797455702,
  "expiration": "2018-09-25T02:32:00",
  "operations": [[
      0,{
        "fee": {
          "amount": 2089843,
          "asset_id": "1.3.0"
        },
        "from": "1.2.17",
        "to": "1.2.19",
        "amount": {
          "amount": "15000000000",
          "asset_id": "1.3.0"
        },
        "memo": {
          "from": "DANG6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
          "to": "DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz",
          "nonce": "13404250333745460477",
          "message": "77b5b980c84875854facd2a1e123e331"
        },
        "extensions": []
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "205b2dc7991f3bfad3a3bd3431344659eafd757fc5cbf25d0ab0c169a5db5e9d4330d2b80bb2b0db34591b7703985e883b16e66ce270357deccb339da0c81138e1"
  ]
}




unlocked >>> list_account_balances gamma
list_account_balances gamma
150000 DANG






import_key gamma 5K2zDQA7b99sLYzVS3FsUbRXoJQ92C8Uk3norPB5Qt4s3wEmrDt






upgrade_account gamma true




unlocked >>> upgrade_account gamma true
upgrade_account gamma true
{
  "ref_block_num": 584,
  "ref_block_prefix": 1231204897,
  "expiration": "2018-09-25T02:34:40",
  "operations": [[
      8,{
        "fee": {
          "amount": 1000000000,
          "asset_id": "1.3.0"
        },
        "account_to_upgrade": "1.2.19",
        "upgrade_to_lifetime_member": true,
        "extensions": []
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "1f219c42ccfef1591008d0af023a98fe9ecfdd8858d906546ee366f5454cd257be666580b114beef77b10bb72beb2bd9626aca9903924bec0566215300015c0892"
  ]
}








unlocked >>> list_account_balances gamma
list_account_balances gamma
140000 DANG




create_witness gamma "" true

unlocked >>> create_witness gamma "" true
create_witness gamma "" true
{
  "ref_block_num": 602,
  "ref_block_prefix": 1933736356,
  "expiration": "2018-09-25T02:36:25",
  "operations": [[
      20,{
        "fee": {
          "amount": 500000000,
          "asset_id": "1.3.0"
        },
        "witness_account": "1.2.19",
        "url": "",
        "block_signing_key": "DANG8ULYVigdMytvrMcrQiAAvW2q7o7RpFH1drx1TGxkZcBt2PfuRq"
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "2017cc63d9ecd9e32b2b20a55b21e759bb95931c68458951fbb11a8066758be6353b5a4c9427487cb0f7368d3a22995b96b1a6eed4dd9c5220840a0bad8984b213"
  ]
}





unlocked >>> get_witness gamma
get_witness gamma
{
  "id": "1.6.13",
  "witness_account": "1.2.19",
  "last_aslot": 0,
  "signing_key": "DANG8ULYVigdMytvrMcrQiAAvW2q7o7RpFH1drx1TGxkZcBt2PfuRq",
  "vote_id": "1:23",
  "total_votes": 0,
  "url": "",
  "total_missed": 0,
  "last_confirmed_block_num": 0
}




vote_for_witness gamma gamma true true



unlocked >>> vote_for_witness gamma gamma true true
vote_for_witness gamma gamma true true
{
  "ref_block_num": 627,
  "ref_block_prefix": 1005997201,
  "expiration": "2018-09-25T02:38:30",
  "operations": [[
      6,{
        "fee": {
          "amount": 2005664,
          "asset_id": "1.3.0"
        },
        "account": "1.2.19",
        "new_options": {
          "memo_key": "DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz",
          "voting_account": "1.2.5",
          "num_witness": 0,
          "num_committee": 0,
          "votes": [
            "1:23"
          ],
          "extensions": []
        },
        "extensions": {}
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "2077afde368185da153de209780913b9687ccb9ce3dccd509c5982d26ada5b00ce38b8dfa8a6c715ace342c354fda25081382c005897993f8576bc8214e76503ca"
  ]
}





unlocked >>> list_account_balances gamma
list_account_balances gamma
134979.94336 DANG




unlocked >>> get_witness  gamma
get_witness  gamma
{
  "id": "1.6.13",
  "witness_account": "1.2.19",
  "last_aslot": 0,
  "signing_key": "DANG8ULYVigdMytvrMcrQiAAvW2q7o7RpFH1drx1TGxkZcBt2PfuRq",
  "vote_id": "1:23",
  "total_votes": "13899598868",
  "url": "",
  "total_missed": 26,
  "last_confirmed_block_num": 0
}

import_key gamma 5K2zDQA7b99sLYzVS3FsUbRXoJQ92C8Uk3norPB5Qt4s3wEmrDt

get_private_key DANG8ULYVigdMytvrMcrQiAAvW2q7o7RpFH1drx1TGxkZcBt2PfuRq




unlocked >>> suggest_brain_key
suggest_brain_key
{
  "brain_priv_key": "ABLATE VOWED GAMONT SCRAPIE SENNA TOBIRA TOMBLET TABERNA OBJECT CERMET RECASH IDYLISM TINNERY NERVINE CLADINE CRYPTIC",
  "wif_priv_key": "5JLLcMwsyefvBgR24sXxmbCgFEvvSidaSham2EN7ZDRTRvNGbvb",
  "pub_key": "DANG5NNKNUuAn5aXrs9KiHkwo8n2EQUumZ3f2uLzrJhXQv8VveSGH2"
}
unlocked >>>



update_witness gamma "" DANG5NNKNUuAn5aXrs9KiHkwo8n2EQUumZ3f2uLzrJhXQv8VveSGH2 true


unlocked >>> update_witness gamma "" DANG5NNKNUuAn5aXrs9KiHkwo8n2EQUumZ3f2uLzrJhXQv8VveSGH2 true
update_witness gamma "" DANG5NNKNUuAn5aXrs9KiHkwo8n2EQUumZ3f2uLzrJhXQv8VveSGH2 true
{
  "ref_block_num": 809,
  "ref_block_prefix": 868300088,
  "expiration": "2018-09-25T03:13:05",
  "operations": [[
      21,{
        "fee": {
          "amount": 2000000,
          "asset_id": "1.3.0"
        },
        "witness": "1.6.13",
        "witness_account": "1.2.19",
        "new_signing_key": "DANG5NNKNUuAn5aXrs9KiHkwo8n2EQUumZ3f2uLzrJhXQv8VveSGH2"
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "1f75f0c12b0beb4b72f6d409115bf4181dc2b9a9469d79419a889ae4998d66f30148dd95ec9b3ec2fb53fcfa70f14a47d9ea3f6715d553e77889c9da5124279e67"
  ]
}







unlocked >>> get_witness gamma
get_witness gamma
{
  "id": "1.6.13",
  "witness_account": "1.2.19",
  "last_aslot": 0,
  "signing_key": "DANG5NNKNUuAn5aXrs9KiHkwo8n2EQUumZ3f2uLzrJhXQv8VveSGH2",
  "vote_id": "1:23",
  "total_votes": "13899598868",
  "url": "",
  "total_missed": 36,
  "last_confirmed_block_num": 0
}



get_private_key DANG5NNKNUuAn5aXrs9KiHkwo8n2EQUumZ3f2uLzrJhXQv8VveSGH2










unlocked >>> list_account_balances gamma
list_account_balances gamma
134959.94336 DANG











unlocked >>> suggest_brain_key
suggest_brain_key
{
  "brain_priv_key": "CHORINE COWGRAM BEDWAYS NIPPER BIGA KIDNEY FEASTER UNLOCAL CHOOSY CASHEL TURNIP WHILOM UNREST PEOTOMY DOVISH TERAS",
  "wif_priv_key": "5K6EyVVLv2KagLCD94A3W2EDu64M7oVH5zLWwiJmriRhjMRrET5",
  "pub_key": "DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU"
}




register_account simon DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU gamma gamma 0 true



unlocked >>> register_account simon DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU gamma gamma 0 true
register_account simon DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU gamma gamma 0 true
{
  "ref_block_num": 820,
  "ref_block_prefix": 191809357,
  "expiration": "2018-09-25T03:23:40",
  "operations": [[
      5,{
        "fee": {
          "amount": 200014062,
          "asset_id": "1.3.0"
        },
        "registrar": "1.2.19",
        "referrer": "1.2.19",
        "referrer_percent": 0,
        "name": "simon",
        "owner": {
          "weight_threshold": 1,
          "account_auths": [],
          "key_auths": [[
              "DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU",
              1
            ]
          ],
          "address_auths": []
        },
        "active": {
          "weight_threshold": 1,
          "account_auths": [],
          "key_auths": [[
              "DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU",
              1
            ]
          ],
          "address_auths": []
        },
        "options": {
          "memo_key": "DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU",
          "voting_account": "1.2.5",
          "num_witness": 0,
          "num_committee": 0,
          "votes": [],
          "extensions": []
        },
        "extensions": {}
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "20397e4f65c1f45772dc0ccf189ebae04b76dd60980278f73adf7fc47f972ca9394c3d2a473b13c24f68235daec53187bf26488503e46afa712be93b3a1614c495"
  ]
}







transfer gamma simon 124959 DANG "test DANG cash" true
unlocked >>> transfer gamma simon 124959 DANG "test DANG cash" true
transfer gamma simon 124959 DANG "test DANG cash" true
{
  "ref_block_num": 822,
  "ref_block_prefix": 2138315747,
  "expiration": "2018-09-25T03:25:30",
  "operations": [[
      0,{
        "fee": {
          "amount": 2105468,
          "asset_id": "1.3.0"
        },
        "from": "1.2.19",
        "to": "1.2.20",
        "amount": {
          "amount": "12495900000",
          "asset_id": "1.3.0"
        },
        "memo": {
          "from": "DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz",
          "to": "DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU",
          "nonce": "11963098456204392464",
          "message": "d4aac6d97a99d1e991435de740d8e7224c4a45941dbec98a414dfe346d876efd"
        },
        "extensions": []
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "2006aca1fc9d79d54d3c9632fefff96538d7250e7c3b77c2b0589a8f4daedaefa62f819f3608a40177ac9b0528a2f787360defc0f11e3b4774afa691587cdfe44a"
  ]
}





unlocked >>> list_account_balances simon
list_account_balances simon
124959 DANG






import_key simon 5K6EyVVLv2KagLCD94A3W2EDu64M7oVH5zLWwiJmriRhjMRrET5



upgrade_account simon true



unlocked >>> upgrade_account simon true
upgrade_account simon true
{
  "ref_block_num": 825,
  "ref_block_prefix": 3121357305,
  "expiration": "2018-09-25T03:28:30",
  "operations": [[
      8,{
        "fee": {
          "amount": 1000000000,
          "asset_id": "1.3.0"
        },
        "account_to_upgrade": "1.2.20",
        "upgrade_to_lifetime_member": true,
        "extensions": []
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "2023e5ef5cc2549068bdc6c777467c13ebfa07f0a7d8241a5d77c880de27390abf69464ded4a3f1fc3a85e0ccad46f002b1883b2e66f890ca4e52da6f30128d0c9"
  ]
}
unlocked >>> list_account_balances simon
list_account_balances simon
114959 DANG



create_witness simon "" true



unlocked >>> create_witness simon "" true
create_witness simon "" true
{
  "ref_block_num": 826,
  "ref_block_prefix": 233683449,
  "expiration": "2018-09-25T03:29:20",
  "operations": [[
      20,{
        "fee": {
          "amount": 500000000,
          "asset_id": "1.3.0"
        },
        "witness_account": "1.2.20",
        "url": "",
        "block_signing_key": "DANG7cuUocqiVcnJQUcQbUhnGryFCaaK3vHGS27R8Qh6itgyukv9ri"
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "204c878b67e95d0a314b27d6a9c6cbaeb74b1e5ad9a0b1abb3a2693bea831420ff3e47805bb7f28a485b04913798190d5bd53d3696f1959ff474d6dc5f3a2f5e49"
  ]
}



unlocked >>> list_account_balances simon
list_account_balances simon
109959 DANG





get_witness simon





unlocked >>> get_witness simon
get_witness simon
{
  "id": "1.6.14",
  "witness_account": "1.2.20",
  "last_aslot": 0,
  "signing_key": "DANG7cuUocqiVcnJQUcQbUhnGryFCaaK3vHGS27R8Qh6itgyukv9ri",
  "vote_id": "1:24",
  "total_votes": 0,
  "url": "",
  "total_missed": 0,
  "last_confirmed_block_num": 0
}



unlocked >>> dump_private_keys
dump_private_keys
[[
    "DANG7cuUocqiVcnJQUcQbUhnGryFCaaK3vHGS27R8Qh6itgyukv9ri",          !!!!!
    "5J9xzH73fuxAeeN44xzLF2DhRWSVyzDNp9yBWYHYU2AL69scoVV"
  ],[
    "DANG7MXd2ZeZk8akrUcoXZE9QsJKF3mxaFGhpVkQ5bSnyCRXtf2HKz",
    "5K2zDQA7b99sLYzVS3FsUbRXoJQ92C8Uk3norPB5Qt4s3wEmrDt"
  ],[
    "DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU",
    "5K6EyVVLv2KagLCD94A3W2EDu64M7oVH5zLWwiJmriRhjMRrET5"
  ],[
    "DANG6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
    "5KQwrPbwdL6PhXujxW37FSSQZ1JiwsST4cqQzDeyXtP79zkvFD3"
  ],[
    "DANG7Wputbcsm7SGL2DmojYhzJf5KhMPfvKZMp8uNBcxnxkfH2N9cU",
    "5JWELcaUahxBwxciroR4fZQyDhY3NpQvNK84YHNLuXzR3ygv26u"
  ]
]



vote_for_witness simon simon true true

unlocked >>> vote_for_witness simon simon true true
vote_for_witness simon simon true true
{
  "ref_block_num": 830,
  "ref_block_prefix": 4158223785,
  "expiration": "2018-09-25T03:33:15",
  "operations": [[
      6,{
        "fee": {
          "amount": 2005664,
          "asset_id": "1.3.0"
        },
        "account": "1.2.20",
        "new_options": {
          "memo_key": "DANG6iqSbppqiuCdnsJngAaH7ae3wmuntzQTvimWh8UuVFNZpJ4rSU",
          "voting_account": "1.2.5",
          "num_witness": 0,
          "num_committee": 0,
          "votes": [
            "1:24"
          ],
          "extensions": []
        },
        "extensions": {}
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "1f7873353e349d0d21978b508902b7f425d7c252ca48a2ffe5a822e03e577623153e56f8d3e55e519bd344e9217889769d55e7da495dd50fbcd8c055c7ce02cc37"
  ]
}







将以下信息添加进去
```json
witness-id = "1.6.14"
private-key = ["DANG7cuUocqiVcnJQUcQbUhnGryFCaaK3vHGS27R8Qh6itgyukv9ri","5J9xzH73fuxAeeN44xzLF2DhRWSVyzDNp9yBWYHYU2AL69scoVV"]
```










```