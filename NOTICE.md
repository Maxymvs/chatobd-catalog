# ChatOBD manufacturer catalog

Adapted from the OBDb catalog (OBDb contributors (https://github.com/OBDb)), licensed CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/).
This adapted catalog is licensed CC BY-SA 4.0 too; see LICENSE.

## Changes

Each file under slices/ holds one model year of one OBDb repository. Filtered to the engine and transmission commands recorded by OBDb for this model year, and converted to ChatOBD's format.
Only commands OBDb recorded on a real car of that model year (command_support.yaml) with a recorded reply are kept; definitions OBDb marks for debugging are dropped; signal names that carry addressing are dropped. Where native replay rules apply, commands require intact original ISO-TP recordings and each retained signal fits and has an expected value in every recording. Additional modules are restricted to their explicitly selected repositories, years and read commands. The selected Honda and Acura engine profiles use original normal-fixed CAN recordings and retain only the listed numeric signals for each read. Signals whose recorded values can't be what their name says are dropped. The 2024 BMW M2 engine profile uses exact-year extended-address captures and retains one evidenced numeric signal for each of five reads.

## Sources

Batch batch-8, repositories pinned on 2026-12-23. Every repository and commit is listed in SOURCES.json.

- OBDb/Acura-RDX at 12a9242a301008768c169f096725821b36de90cf
- OBDb/Audi-A3 at 06eb702a69b2780d59950299a7bd0c8f2bc34ffc
- OBDb/Audi-A3-e-tron at 213f57c0e2b6f4ece6edf25c9d075822862492ba
- OBDb/Audi-A5 at 28df825b49715f18d2c66fb62256cdecf87290eb
- OBDb/Audi-A7 at c40b61d45b3a527131db934cd3f76b745eb6ba37
- OBDb/Audi-Q3 at a63d49e5f62e706ecbb89ac0a81278203f805231
- OBDb/Audi-Q5 at 7366d7667561c56326eb6564ca674854ce0ae5d0
- OBDb/Audi-Q7 at 0598fd1d10daff60f04ccb42571cf566b2df1acf
- OBDb/Audi-Q8 at 46f28b247313fd37c231ee36b7fbfa4882a01039
- OBDb/Audi-Q8-e-tron at 28d567bfebd9175afec704b107d0206a06740e1a
- OBDb/Audi-RS-5 at 515459c490367a03ad303016f26834441eec3798
- OBDb/Audi-RS-e-tron at 542d4eea9ab6d7970734c5c1d19ecb34476bd683
- OBDb/Audi-S3 at 0321245fa3f44e93957503b8695bd37b73fd2e08
- OBDb/Audi-S4 at 920e0ab3a2683b4f35581bd3db1cfdc716be9552
- OBDb/Audi-S5 at 10ec68f31d86dff8cafcf169c9f243c402fc444d
- OBDb/Audi-S6 at e2290c4d0ad0ba2d3aa31ab986249e577ea5d81c
- OBDb/Audi-SQ7 at 7843cdf99b27147d6696e87ad7306d83f7f0094e
- OBDb/Audi-TTS at 5e66ad311af4998a24c59013de6b28aa684fe9c4
- OBDb/Audi-e-tron at 526d1a900665b406b8dec5db4b6bb6a165393ad2
- OBDb/Audi-e-tron-GT at 8e025f9eba21e4882be26ba1affa3f078a51cae9
- OBDb/BMW-M2 at cdfc01f7267033cbb6707f7f4e1f3ae033aca46e
- OBDb/Chevrolet-Blazer at 310cd173cf2dc860f121cc57debe57a05ce2246e
- OBDb/Chevrolet-Colorado at f73d35e23281e7535a8b1bfdb75256faf5bc2693
- OBDb/Chevrolet-Equinox at 448e37691297893db8b27c7646142a53a08bb164
- OBDb/Chevrolet-Malibu at a3f41e4162becc51f86198931fa94209f65762c5
- OBDb/Chevrolet-Silverado-1500 at 8f1de92ea8bf0ab89bc42b67983f0c6b8208a958
- OBDb/Chevrolet-Silverado-2500 at 4bdfe519410995a3d26fb3200370086869496934
- OBDb/Chevrolet-Tahoe at de73dc0fa6a18371d0ffac2943c64e6fc1884f36
- OBDb/Chevrolet-Traverse at 0e16776d9136c7d41164696e22bb63b9ed923dca
- OBDb/Chevrolet-Trax at 7510d6400b484f361822dd2d9714780916bfaaf2
- OBDb/Ford-Bronco at 14b83539ea06009c1abc8e4631343b328664af33
- OBDb/Ford-Bronco-Sport at 7326087eaa7d04b1ee4d5e4603b12482069a8e46
- OBDb/Ford-Edge at 09830988d490461b3a0305ac9bbf1f304d137529
- OBDb/Ford-Escape at 0a22ab58a360479d607e8136b73a41f3546b78d3
- OBDb/Ford-Expedition at 25022d3e63cc4e6e3fa41052891cf8568f2ac607
- OBDb/Ford-Explorer at b5380a17f2b45c075e3c196211f860c29a147e8b
- OBDb/Ford-F-150 at 972552b4508c5d43f826a4b40ebab9b22a0616ab
- OBDb/Ford-F-250 at 1e6cac73c1d4ef9d72a124932c666e352eb5c7ca
- OBDb/Ford-F-350 at cb83b582ffc292fea7072da0dec45250b311cfc7
- OBDb/Ford-Focus at 40c5755a460b0bcc55d5667878912f2c3702d41e
- OBDb/Ford-Fusion at 8948e0bccceea65711f0c2ea9a63b93659544815
- OBDb/Ford-Maverick at e69640418566ef927ab7b05b5cac4038196d8960
- OBDb/Ford-Mustang at c5ffd214d81a49041b2d66d1e49ca984680e9b3f
- OBDb/Ford-Ranger at f867886c47c4713a952cf03234e5a87c4cd4d8f0
- OBDb/Ford-Transit at 1fb13b56ea6978ec2fb8d4c2a38b61769e62e2b1
- OBDb/GMC-Canyon at a7011f82bb40b106df261f6892304f3954078280
- OBDb/GMC-Terrain at c29beca5db83e0dc30fa209a7f4bf371c22300de
- OBDb/Honda-Ridgeline at d1b9b546f1b66ad2f89e4c9be60465fb685d9375
- OBDb/Jeep-Gladiator at ecc5e744758bf90b7540a7e0c00ecd4c51e1c4de
- OBDb/Jeep-Grand-Cherokee at 5ec0589b10039c51bd66aff1ead8bede03ebdbdc
- OBDb/Jeep-Wrangler at cdb8d630c820ca56cb74c6e83b66eaf4fb78b0ef
- OBDb/Lexus-CT-200h at 04330415f37c918d8fdbc5e75e1c960cfd249b6f
- OBDb/Lexus-ES-300h at 6bd6c3da4a6cef031b8a88b952f7a66dc9b5bb88
- OBDb/Lexus-GX-460 at 0c3e02225d5e76619b9e06684e73b5d5e95c177d
- OBDb/Lexus-GX-470 at a67201a8be05861dfec62d59856f3e5bb3fbf341
- OBDb/Lexus-RX at 82d862fcf11c836958f200fa12da13db783a0d15
- OBDb/Lincoln-Navigator at 7b0227f052f485a9f520f47815fb82cba321e437
- OBDb/Mazda-3 at c98e98a03b4fd18e997758081df531f69b191f54
- OBDb/Mazda-6 at 0bd7b9d3290957912e309a5d345bf3e61d6c061e
- OBDb/Mazda-CX-30 at b95c1238223b85e3c225dc390afc4b5567336416
- OBDb/Mazda-CX-5 at f769e3dfeeb769f7bfbdbd7f8402f907716963e7
- OBDb/Mazda-MX-5 at 09125d1aa98e9d5a19a6c4646c26f68de679f26b
- OBDb/Porsche-718 at 5ac27a4119dc2fa637ae063522d81c58cc9910e7
- OBDb/Porsche-911 at dce5ec90d060200a452ab0b7dd4db79f5762cb6e
- OBDb/Porsche-Cayman at 6a39d75c3c99968f851ba1baf7a5129eea198960
- OBDb/Porsche-Macan at ea4ebac2543b4eace07e6297c2a22958138b4f20
- OBDb/Porsche-Panamera at b324b65b4c7ecdb14e2f7b4ac7e62c2f2eb28176
- OBDb/Porsche-Taycan at 3948ac455461c2e8cf1160fef976e153cf3da6c6
- OBDb/Ram-1500 at 18235906e7c84755075175e480a4ccdd0d4a66b9
- OBDb/Ram-2500 at b2f7c91ea454134609667c3a521ee33f42148d76
- OBDb/Subaru-Ascent at 98fa4a3a13a6d1bda4f7c4a313f366513e9df2b4
- OBDb/Subaru-Crosstrek at cd9d7525969d16ebb87150a0f87ef79312faa252
- OBDb/Subaru-Impreza at a9f7a53c9160302186290c58049051c58765950f
- OBDb/Subaru-Outback at 4d11cfc4ef0c4f84c95e803384ca2b54b6934543
- OBDb/Toyota-4Runner at c307b0599d0d53ed5b79320108c4d4a389a1800b
- OBDb/Toyota-Avalon-Hybrid at 5ec87291cdcdfc704128a55f8436386c1dff2728
- OBDb/Toyota-Camry at 6cc0301642cdb993133279f9275902c2e10111e6
- OBDb/Toyota-Camry-Hybrid at 60707ab2886ddf1b776c9f6276c6ec0db85d2023
- OBDb/Toyota-Corolla at e19fb09dc67bf0f1c9761f9c7d2c871f69a49004
- OBDb/Toyota-FJ-Cruiser at e77911ab6de3a5f79598130fc61c59b2b6308f7d
- OBDb/Toyota-Matrix at 1069c568fc1fd10c98ba6bec37384483aab11601
- OBDb/Toyota-Prius at 294f133c29a238b984bc96e32a274ba9f932f754
- OBDb/Toyota-Prius-v at edb9204f0b2f5293ef71c4492a347c90e6f6d1f9
- OBDb/Toyota-RAV4 at 0bbbfc0e0c3a3a9947ce830f129af3d228c9a79a
- OBDb/Toyota-RAV4-Hybrid at 77052d5a34b9fe38aa14e28dad608cea9f34fdb0
- OBDb/Toyota-Sequoia at bc485189df6d600cc92e97a01e57a8e317734490
- OBDb/Toyota-Sienna at 341091253e1c956761cd2bb918f1bb76f30e92a0
- OBDb/Toyota-Tacoma at 9a140b6a217d0b21a12e82565d4de63b29a36537
- OBDb/Toyota-Tundra at f0d38be25cb21807b9e9a0dc7e11ea950d39137c
- OBDb/Toyota-Yaris at 56f333f47963305748cb97db40d8a9c8e439aa15
- OBDb/Volkswagen-Arteon at d9c77792b4374d7e7603eb21745962051cf7993a
- OBDb/Volkswagen-Atlas at 20039ac866e02fe07f54db1b3abdfe581715e46a
- OBDb/Volkswagen-Golf at 4f5b2be4dcb647b194ad6b56c35ede0480d6bfdf
- OBDb/Volkswagen-Jetta at f3e928ba141ac48c61be73ba3220131ba293e461
- OBDb/Volkswagen-Jetta-GLI at 1d025008945bbbf18707e011dee69f62956b1d9c
- OBDb/Volkswagen-Taos at 01033aa5941163605d964bba6f21e2c7ff07a9bc
- OBDb/Volkswagen-Tiguan at 0cab6f3420306688732bb82855bab0e6ede04dd6
- OBDb/Volkswagen-e-Golf at 5a8249ea6821a3be8185928ea1043c06a75ec686
