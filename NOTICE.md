# ChatOBD manufacturer catalog

Adapted from the OBDb catalog (OBDb contributors (https://github.com/OBDb)), licensed CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/).
This adapted catalog is licensed CC BY-SA 4.0 too; see LICENSE.

## Changes

Each file under slices/ holds one model year of one OBDb repository. Filtered to the engine and transmission commands recorded by OBDb for this model year, and converted to ChatOBD's format.
Only commands OBDb recorded on a real car of that model year (command_support.yaml) with a recorded reply are kept; definitions OBDb marks for debugging are dropped; signal names that carry addressing are dropped. Where native replay rules apply, commands require intact original ISO-TP recordings and each retained signal fits and has an expected value in every recording. Additional modules are restricted to their explicitly selected repositories, years and read commands. The selected Honda and Acura engine profiles use original normal-fixed CAN recordings and retain only the listed numeric signals for each read. The 2024 BMW M2 engine profile uses exact-year extended-address captures and retains one evidenced numeric signal for each of five reads.

## Sources

Batch batch-6, repositories pinned on 2026-11-30. Every repository and commit is listed in SOURCES.json.

- OBDb/Acura-RDX at 12a9242a301008768c169f096725821b36de90cf
- OBDb/Audi-A3 at 2d2123405b51eb2af7b00d87e42d4d68eb614216
- OBDb/Audi-A3-e-tron at 213f57c0e2b6f4ece6edf25c9d075822862492ba
- OBDb/Audi-A5 at be57f4d4ceed6093c67cb8c031051e53de61655c
- OBDb/Audi-A7 at 1d914c5dd0a41f92a6d60080e60c074e9761b780
- OBDb/Audi-Q3 at 39612010ec6d365d89f8f9801034083c71dc99c8
- OBDb/Audi-Q5 at 28564e03c7701235fdb67e9be72ec38f1cd6fdb1
- OBDb/Audi-Q7 at ef498f0d71333d70d94e7e09249b9291da083947
- OBDb/Audi-Q8 at 27f1e3fd4e7207b183bd56823fa10de744620236
- OBDb/Audi-Q8-e-tron at 6a5caaab0154bae9c9bca711d21cb06115ae1d8f
- OBDb/Audi-RS-5 at 92ae0b00be24e7d19758d682f10dbd438f8b2468
- OBDb/Audi-RS-e-tron at ed482c62d7f0e6cf777a9f7398b90ee8ae4d2ad2
- OBDb/Audi-S3 at 528296c6e5b85cc7a343a08deb54b9c84e79133b
- OBDb/Audi-S4 at bcf8b164956b513198174bdffd19faf5759366bc
- OBDb/Audi-S5 at 79dc03738d88054bbe7ba98ca2653dfef902d90c
- OBDb/Audi-S6 at f241617e36751eead5bcac3e0b3ed242c3e3c450
- OBDb/Audi-SQ7 at 50f554d42db69f3d21a4a3cc21fa32960921b4c6
- OBDb/Audi-TTS at f3433b190ec583d056adde882d45c43478c72f71
- OBDb/Audi-e-tron at e72194c9711337612e974103f18c4a8eb86729b2
- OBDb/Audi-e-tron-GT at db3cd8ba27f1b730d0cff3139d4347b96860d9b9
- OBDb/BMW-M2 at cdfc01f7267033cbb6707f7f4e1f3ae033aca46e
- OBDb/Chevrolet-Blazer at bb970ebd5fc8f02993e9ae2dc268f22b9016ef57
- OBDb/Chevrolet-Colorado at 257f2c0e45acc9364e19e2f085dfe709950f9f1d
- OBDb/Chevrolet-Equinox at 5faebb583a6e60bd7e08d32a3b554d0594a64065
- OBDb/Chevrolet-Malibu at 23b559817ce0357cbef5f693fa60f9b3d9ad71ed
- OBDb/Chevrolet-Silverado-1500 at cf78d05f8e4e7def8fffaa903c57d02aae594448
- OBDb/Chevrolet-Silverado-2500 at 57158e110eba52667221792f284db2aac2baf8ce
- OBDb/Chevrolet-Tahoe at 85209a730d0895fd31af48a6d6d7b2bb74435510
- OBDb/Chevrolet-Traverse at 961563de691be422cd0cbad545f9658e2fd9beb4
- OBDb/Chevrolet-Trax at d9eb50c81eb7b843a360f2f52baaae88af389b12
- OBDb/Ford-Bronco at 93c15697a3aa0335dd8187124a17591b61892b87
- OBDb/Ford-Bronco-Sport at d9d38b017cd108f760177739d7d790a16d948211
- OBDb/Ford-Edge at 04675fa3d912fb2be027327bf26ef29973d62007
- OBDb/Ford-Escape at 1e1d450bed8c38b7986f08f876450d9e710f51d5
- OBDb/Ford-Expedition at 3db64a5b170e0c7c77e64f1b2b99d7717856109e
- OBDb/Ford-Explorer at 3627e6abb03493f5e31fd17e7addacc41a3a32e2
- OBDb/Ford-F-150 at eb6b2da9c03d6397f5f46e2783f26d7a7f92fa9b
- OBDb/Ford-F-250 at 6eefb9276a3263cf781c8694d45c031d4722cdd0
- OBDb/Ford-F-350 at 91e9cc052bcfc5425975009cc6d097888931ba85
- OBDb/Ford-Focus at 850339a60bdf42c79ed906bb810019a763677d17
- OBDb/Ford-Fusion at 543a635e2c2747680fbe1a9f1bb0c766dc640dac
- OBDb/Ford-Maverick at c39396478d25ea3d599bcee29565f34b9c375cd2
- OBDb/Ford-Mustang at 6fd9ff04e213dce63c3e5a69a5cc92bff8d12400
- OBDb/Ford-Ranger at 8b4140047bf95e69ab7b95d745c1cb16604daa2f
- OBDb/Ford-Transit at cb4667c469e512a0d558f06485ac5309435a88a2
- OBDb/GMC-Canyon at 69ef60ff193d16a8795385a5b8dd0ee14e7dec73
- OBDb/GMC-Terrain at c0bf478f14cd36b640a6de866781675406fb0b3b
- OBDb/Honda-Ridgeline at d1b9b546f1b66ad2f89e4c9be60465fb685d9375
- OBDb/Jeep-Gladiator at ca3288bc6b8070867c4c49d7ce56434d85c9eec3
- OBDb/Jeep-Grand-Cherokee at ba889275d125f267809bdec8d57303a856af1249
- OBDb/Jeep-Wrangler at b420800e58cf8db39797fbaa6b82e7f5efd13273
- OBDb/Lexus-CT-200h at 557de941e3374516a6afdf2abd212bf5cf66ae99
- OBDb/Lexus-ES-300h at 4c11be77cd57f65bd0e740f6b8e5e505cf9c20ca
- OBDb/Lexus-GX-460 at b142e8bd5e28db6d65c62a53dd94255b933c4f74
- OBDb/Lexus-GX-470 at 5525b76c29292cd136a1c88718f8ebfb966980a6
- OBDb/Lexus-RX at 6d8e3a9b87e78eb3b9eb98870e11573d8130d4d1
- OBDb/Lincoln-Navigator at 01d4f950abf59c1f1d4e1a8f8f217c329cc9339d
- OBDb/Mazda-3 at 7182b154bdd1b6d91c9040fdc3534804b10bc94c
- OBDb/Mazda-6 at dde50d0d9be98864a98478bd93b5ef26ac8c619b
- OBDb/Mazda-CX-30 at 50c082cea6577cdf121228bf78a4dccfa9768744
- OBDb/Mazda-CX-5 at 9a008a90a7322e8932b65dd83853ccc0db43bd32
- OBDb/Mazda-MX-5 at a04d5ac1abe27564c6fe6aa4e5297034e9e6c080
- OBDb/Porsche-718 at de0d49891416d6442684076d564aa3c9acaa0a36
- OBDb/Porsche-911 at 8bc09e2f32b6336be2632b41abe9108edbea6f05
- OBDb/Porsche-Cayman at c07b2c36cb137b9d035b932d7198ed22ce717e6d
- OBDb/Porsche-Macan at 2f9dac7478d35777e7376c0a4ad5bdf7f56db649
- OBDb/Porsche-Panamera at b2d13c8124f717f0971f4ea4b1bf2a2b15fd8637
- OBDb/Porsche-Taycan at 12b90494418d92f8a3e2e613975db49e5d78c2de
- OBDb/Ram-1500 at c6c1bc4280a1ab3b0d543290358f3d8a81e17a13
- OBDb/Ram-2500 at edd164f8dbb3972ef4d838d1f03aa6afe14fd8cf
- OBDb/Subaru-Ascent at 5485a2141128821df8ba6bc83ad5e965edc3ebab
- OBDb/Subaru-Crosstrek at e50339d8a984de2051edbbd933a49be4b86942e1
- OBDb/Subaru-Impreza at 704f32f699114082b573518ba645cade8f16c8bb
- OBDb/Subaru-Outback at fea84a62f8d58179e48a6edf43153ded43f704f9
- OBDb/Toyota-4Runner at 8b0e521390cbd595a3b45000ac145ac48a6806bc
- OBDb/Toyota-Avalon-Hybrid at 64b2c7a73df8654f4a238dfaae3c287b9e84a030
- OBDb/Toyota-Camry at b84bb430b6b7e5a38f1ccc15bf6a88d25d550198
- OBDb/Toyota-Camry-Hybrid at 119ce404b349cae18c7ccc63ea43de840fb5dafc
- OBDb/Toyota-Corolla at cd46c20931c6ab9932ab5d05f1678951e195a5cb
- OBDb/Toyota-FJ-Cruiser at 6e2426ceb6dd6d9189a084b823e4df21ae4e718d
- OBDb/Toyota-Matrix at ceeac4f053a1146b467fca56d87f3703022d316b
- OBDb/Toyota-Prius at b32047f3a9843bdf85fbb925292a90f8838e5299
- OBDb/Toyota-Prius-v at 93660b6d53c0cea817e8d47644e24842d60d7b1b
- OBDb/Toyota-RAV4 at 68908be28466c6979750c27bc9b180673db2943d
- OBDb/Toyota-RAV4-Hybrid at b598ef57ac9f62a2a4cf4aa0a44450cc0a09c0d2
- OBDb/Toyota-Sequoia at d468f15b196f873e392e4dd17052e3c5cdc0143d
- OBDb/Toyota-Sienna at 818ddc2b428833d3898eee9fe44d3e404e56e0aa
- OBDb/Toyota-Tacoma at 9236c08b162898ee2fabd154cc06e3f5be123287
- OBDb/Toyota-Tundra at 60872f38f4c628ec61dc60e12abf0d8f6f801f07
- OBDb/Toyota-Yaris at 9b02c060a81ef43dfaa6550c13696f059156cacc
- OBDb/Volkswagen-Arteon at dc8ea529728823cc869a14bc4734b2730c647be8
- OBDb/Volkswagen-Atlas at 0ce55d6a4e88bb39269736936fd6eaaed77af5f7
- OBDb/Volkswagen-Golf at e43badb8e8a1404d85d789c01ab77ec67d085329
- OBDb/Volkswagen-Jetta at ae9641c9c2516cbb438fec453968f8a11c5059e7
- OBDb/Volkswagen-Jetta-GLI at 4a97ca711b73b9aed123b8d6dd289dd0b0f67a28
- OBDb/Volkswagen-Taos at 3896d36b7c84e73d60c7cde51f20e6f4c9c517d6
- OBDb/Volkswagen-Tiguan at 96c529d051815655905af83a45dda81df5288b60
- OBDb/Volkswagen-e-Golf at 520d5045a5de7e82e65840974bf7696b64f03be1
