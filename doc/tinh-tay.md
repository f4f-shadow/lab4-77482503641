# Tinh tay 13 x 11, W = 4

| cnt | mplier | mplier[0] | mcand     | acc truoc | acc sau   |
|-----|--------|-----------|-----------|-----------|-----------|
| 0   | 1011   | 1         | 0000 1101 | 0000 0000 | 0000 1101 |
| 1   | 0101   | 1         | 0001 1010 | 0000 1101 | 0010 0111 |
| 2   | 0010   | 0         | 0011 0100 | 0010 0111 | 0010 0111 |
| 3   | 0001   | 1         | 0110 1000 | 0010 0111 | 1000 1111 |

Ket qua p = 1000 1111 (143, 0x8F)

## Doi chieu dang song 3 x 0x8001, W = 16

- Canh len nhan yeu cau (req_valid = req_ready = 1): 925 ns
- Canh len lam resp_valid len 1: 1085 ns
- So canh clock giua hai thoi diem tren: 16
- Canh len nhan yeu cau ke tiep (phep nhan thu 7): 1105 ns
- acc khi cnt = 0, cnt = 1, cnt = 15: 0x00000000, 0x00000003, 0x00000003
- p khi resp_valid = 1: 0x00018003
- Khop voi make trace tung chu ky? (co / khong): co
