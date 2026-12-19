# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Le Hong An  MSSV: 77482403504

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: `ERROR: Latch inferred for signal `\mul16.\tong' from always_comb process `\mul16.$proc$rtl/mul16.sv:0$4'.` (Verilator `make lint` bao `%Warning-LATCH: rtl/mul16.sv:50:5: Latch inferred for signal 'mul16.tong'`)
- Dong RTL sai va cach sua: Dong 51 trong `rtl/mul16.sv` (`if (mplier[0]) tong = acc + mcand;`) chi gan `tong` khi `mplier[0] == 1`, bo trong nhanh `mplier[0] == 0` nen sinh 32 latch. Sua thanh gan khong dieu kien `tong = acc + mcand;` vi viec chon co nap `tong` vao `acc` hay khong da nam o `if (mplier[0]) acc <= tong;` trong khoi `always_ff`.
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: `tong` chi duoc doc o nhanh `if (mplier[0]) acc <= tong;` trong `always_ff`, tuc dung luc `mplier[0] == 1` khi `tong` vua duoc cap nhat gia tri `acc + mcand`; ca hai testbench chi kiem tra dung sai chuc nang va giao thuc, khong kiem tra phan cung thua (latch).
- Sau khi sua - tong so cell (Number of cells): 364
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87 flip-flop (30 `$_DFFE_PP_` + 3 `$_DFF_P_` + 2 `$_SDFFCE_PN0P_` + 52 `$_SDFFE_PP0P_`) / 0 latch. (Tu tinh theo bang Datapath: `acc` 32 + `mcand` 32 + `mplier` 16 + `cnt` 4 = 84 bit; cong them `state` 2 bit la 86 theo RTL, nhung Yosys ma hoa one-hot 3 trang thai thanh 3 FF nen tong cong la 84 + 3 = 87 FF.)

## Buoc 3 - Chay flow

- Ten thu muc run: `runs/RUN_2026-12-19_09-20-54`
- Thoi gian chay (phut): 1.67 phut (1 phut 40 giay)
- Flow ket thuc voi dong nao: `INFO Flow complete.` (`Classic - Stage 78 - Report Manufacturability` — Antenna/LVS/DRC deu Passed)

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | 735 (trong do co 87 flip-flop `sky130_fd_sc_hd__dfxtp_1`, khop buoc 1d) |
| Dien tich cell (um^2) | 5793.06 |
| Dien tich die (um^2) | 14202.6 |
| Setup worst slack (ns) | 13.2830 (goc `max_ss_100C_1v60`) |
| Hold worst slack (ns) | 0.1033 (goc `min_ff_n40C_1v95`) |
| So vi pham setup / hold | 0 / 0 |

Thu chu ky ngan (CLOCK_PERIOD = 3 ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | -2.7164 |
| So vi pham setup | 256 (tong cac goc; 84 duong vi pham o `max_ss_100C_1v60`) |
| Goc PVT xau nhat (setup) | `max_ss_100C_1v60` |

- Tan so toi da uoc luong (MHz): 148.88 MHz (chu ky nho nhat uoc luong ≈ `20 - 13.2830 = 6.7170` ns; `1000 / 6.7170 ≈ 148.88` MHz)
- Nhan xet doi dien tich lay toc do: So voi ban 20 ns (735 cell, dien tich cell 5793.06 um^2), ban 3 ns tang len 840 cell (+105 cell) va 7100.56 um^2 (+1307.50 um^2, +22.6%) do cong cu upsize cell lon hon va chen them buffer (`222` timing repair buffer) de co dat timing.

## Buoc 5 - Layout

- Kich thuoc die (um x um): 113.935 um x 124.655 um (tu `DIEAREA ( 0 0 ) ( 113935 124655 )`, dien tich `113.935 * 124.655 = 14202.57 um^2`, khop `design__die__area = 14202.6 um^2`)
- Mo ta ngan: cell dat o dau, duong nguon, cay clock: Cac cong I/O (`clk`, `rst`, `req_valid`, `req_ready`, `resp_valid`, `resp_ready`, `a`, `b`, `p`) dat doc 4 bien die; vung core co 37 hang cell chuan (`ROW`) xep ngang deu chua cell logic, 87 flip-flop `sky130_fd_sc_hd__dfxtp_1`, 136 tap cell va decap/fill cell. Luoi nguon (PDN) gom duong `VPWR`/`VGND` tren `met1` chay ngang doc moi hang cell ket hop cac dai nguon lon tren `met4` (va `met2`/`met3`). Day tin hieu dung `li1`, `met1`, `met3` chu yeu di ngang va `met2` chu yeu di doc. Cay clock (CTS) gom 9 `clock_buffer` va 7 `clock_inverter` phan phoi xung `clk` toi 87 flip-flop. Anh layout luu o `doc/layout.png`.

## Buoc 6 - DRC va LVS

- So loi DRC Magic: 0 (`magic__drc_error__count = 0`; `route__drc_errors = 0`)
- So loi DRC KLayout: 0 (`klayout__drc_error__count = 0`)
- Dong ket luan cua Netgen LVS: `Circuits match uniquely.` (607 devices va 637 nets khop giua layout va netlist)
- So vi pham antenna: 0 (`antenna__violating__nets = 0`, `antenna__violating__pins = 0`, `route__antenna_violation__count = 0`)
