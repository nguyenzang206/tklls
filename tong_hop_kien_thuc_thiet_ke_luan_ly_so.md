# Tổng Hợp Chi Tiết Kiến Thức: Thiết Kế Luận Lý Số & Vi Mạch Cơ Bản

Tài liệu này tổng hợp toàn bộ kiến thức lý thuyết, công thức, quy tắc thiết kế, cú pháp Verilog HDL, quy trình công cụ FPGA (Quartus II / Vivado), bài tập thực hành và phân tích mã nguồn RTL/C từ thư mục `c:\Users\vanng\Downloads\thiết kế luận lý số` (*Khóa Vi Mạch Căn Bản* — gồm 15 buổi học, tài liệu hướng dẫn, bài tập và 6 dự án mẫu).

> [!NOTE]
> Thư mục nguồn được chia thành 4 phần (`1-001`, `1-002`, `1-003`, `1-004`) chứa slide PDF (Buổi 1–14), video bài giảng `.mp4` (Buổi 1–14), file bài tập `.docx`, hướng dẫn cài đặt/tạo project Quartus & Vivado `.pdf`, danh sách đề tài tốt nghiệp `.xlsx` và mã nguồn Verilog/C. Tài liệu này được tổng hợp từ toàn bộ slide PDF, file bài tập, tài liệu hướng dẫn và mã nguồn.

---

## Mục Lục Tổng Quan

1. **Phần I — Nền Tảng Mạch Số & Kiến Trúc Hệ Thống (Buổi 1 – Buổi 8)**
   - Buổi 1: Nhập môn Mạch Số, Hệ đếm, Đại số Boolean & Bìa Karnaugh
   - Buổi 2: Mạch Tổ hợp & Mạch Tuần tự (Latches, Flip-Flops, Counters, Registers)
   - Buổi 3: Mạch Tuần tự Nâng cao (Timing, FSM, Tối thiểu hóa & Mã hóa trạng thái)
   - Buổi 4: Khối Lưu trữ, Parallel Datapath & Control Unit
   - Buổi 5: Đặc tả Register-Transfer (FSMD, ASM Chart, Ones-Counter RTL)
   - Buổi 6: Tối ưu hóa Thiết kế (Register / Functional-Unit / Bus Sharing)
   - Buổi 7: Thiết kế Đường ống (Pipelining), Phân tích Định thời Tĩnh (STA) & Lập lịch (Scheduling)
   - Buổi 8: Thiết kế Bộ xử lý Đơn giản dạng Sơ đồ Khối (Block Design)
2. **Phần II — Ngôn Ngữ Verilog HDL, Verification & Triển Khai FPGA (Buổi 9 – Buổi 14)**
   - Buổi 9: Nhập môn HDL, Quy trình CAD/EDA & Cú pháp Verilog Cơ bản
   - Buổi 10: Thiết kế Phân cấp, Module, Primitive Gates & Structural Model
   - Buổi 11: Behavioral Model (Blocking vs Non-blocking, Lỗi Latch)
   - Buổi 12: Thiết kế FSM bằng Verilog & Altera Guidelines
   - Buổi 13: Task/Function, Testbench, Verification & Timing Checks
   - Buổi 14: Thiết kế Vi xử lý 16-bit & Giao tiếp UART trên Vivado FPGA
3. **Phần III — Phân Tích Mã Nguồn Verilog & C Thực Chiến**
   - Buổi 7 RTL: Chained vs. Pipelined & Timing Wrapper
   - UART_Verilog: Bộ thu/phát UART 8N1
   - Buổi 15: Hệ thống Nhân Ma trận – Vector ($Y = A \times X$) qua UART (C Model + RTL + Testbench)
   - Code Mẫu Verilog: `AES128`, `MAC`, `Matrix_Multiplication` (AXI4-Full), `Median_Filter`, `SHA256`
4. **Phần IV — Bài Tập, Hướng Dẫn Công Cụ (Quartus II / Vivado) & Đề Tài Tốt Nghiệp**

---

# PHẦN I: NỀN TẢNG MẠCH SỐ & KIẾN TRÚC HỆ THỐNG (BUỔI 1 – BUỔI 8)

## Buổi 1: Nhập Môn Mạch Số (Introduction to Digital Circuits)

### 1. Hệ thống số & Chuyển đổi cơ số
- **4 hệ đếm cơ bản**:
  - **Decimal (cơ số 10)**: Chữ số `0–9`, trọng số $10^k$.
  - **Binary (cơ số 2)**: Bit `0, 1`, trọng số $2^k$.
  - **Octal (cơ số 8)**: Chữ số `0–7`, trọng số $8^k$.
  - **Hexadecimal (cơ số 16)**: `0–9`, `A(10)–F(15)`, trọng số $16^k$.
- **MSD / MSB** (Most Significant Digit/Bit — bên trái nhất) và **LSD / LSB** (Least Significant Digit/Bit — bên phải nhất).
- **Quy tắc chuyển đổi**:
  - **Bất kỳ $\to$ Thập phân**: Nhân từng chữ số với trọng số tương ứng rồi cộng lại.
  - **Thập phân $\to$ cơ số $b$ ($2, 8, 16$)**: Chia liên tiếp cho $b$ đến khi thương $= 0$; số dư đầu tiên là **LSB**, số dư cuối cùng là **MSB**.
  - **Octal $\leftrightarrow$ Binary**: Nhóm **3 bit** (`000`–`111`).
  - **Hex $\leftrightarrow$ Binary**: Nhóm **4 bit** (`0000`–`1111`).
  - **Octal $\leftrightarrow$ Hex**: Đổi qua trung gian nhị phân rồi gom lại theo nhóm 3 hoặc 4 bit.

### 2. Số học Nhị phân & Biểu diễn Số âm (Bù 2)
- **Unsigned**: Cộng ($1+1=0$ nhớ $1$), Trừ ($0-1=1$ mượn $1$), Nhân (dịch trái tích riêng phần rồi cộng).
- **Sign–Magnitude (Dấu – Độ lớn)**: MSB là bit dấu (`0` dương, `1` âm).
- **Hệ số bù**:
  - **Bù 1 (1's complement)**: Đảo tất cả các bit.
  - **Bù 2 (2's complement)**: Lấy Bù 1 cộng thêm `1`.
  - **Dải biểu diễn $n$-bit có dấu (Bù 2)**: $-2^{n-1} \to +(2^{n-1} - 1)$.
- **Phép cộng/trừ Bù 2**: Cộng bit dấu như bit độ lớn và **bỏ carry-out cuối cùng**; phép trừ quy về $A - B = A + \text{two's-Complement}(B)$.
- **Tràn số (Overflow)**: Xảy ra khi kết quả vượt ngoài dải biểu diễn $n$-bit.
- **Mã khác**: **BCD** (mỗi chữ số `0–9` mã hóa 4 bit), **ASCII-7** (`'A'=65`, `'a'=97`, `'0'=48`).

### 3. Cổng Logic, Đại số Boolean & Bìa Karnaugh (K-map)
- **7 cổng logic cơ bản**: `AND`, `NAND`, `OR`, `NOR`, `XOR` (khác nhau ra 1), `XNOR` (giống nhau ra 1), `NOT`. Thứ tự ưu tiên: `AND` trước `OR`.
- **Các luật Đại số Boolean trọng tâm**:
  - Đồng nhất & Nghịch đảo: $x\cdot 1 = x$, $x\cdot 0 = 0$, $x\cdot x = x$, $x\cdot \overline{x} = 0$, $x + 0 = x$, $x + 1 = 1$, $x + x = x$, $x + \overline{x} = 1$.
  - Phân phối: $x(y+z) = xy + xz$; $x + yz = (x+y)(x+z)$.
  - Hấp thụ & Đa biến: $x + xy = x$; $x + \overline{x}y = x + y$; $\overline{x} + xy = \overline{x} + y$.
  - **DeMorgan**: $\overline{(x+y)} = \overline{x}\cdot\overline{y}$ và $\overline{(x\cdot y)} = \overline{x} + \overline{y}$.
- **Dạng biểu diễn**:
  - **Minterm ($m_i$)**: Tích đủ biến (`1` viết thường, `0` viết bù) $\to$ **Sum of Minterms ($\Sigma$)**.
  - **Maxterm ($M_i$)**: Tổng đủ biến (`0` viết thường, `1` viết bù) $\to$ **Product of Maxterms ($\Pi$)**.
  - **Standard Form**: Sum-of-Products (**SoP**) và Product-of-Sums (**PoS**).
- **Bìa Karnaugh (K-map)**: Ma trận $2^n$ ô (hiệu quả cho $n \le 5$), sắp xếp theo mã Gray (`00, 01, 11, 10`). Khoanh nhóm kích thước $2^k$ (loại bỏ $k$ biến); ô Don't Care (`X`) xem là `1` cho SoP hoặc `0` cho PoS nếu giúp nhóm lớn hơn.

---

## Buổi 2: Mạch Tổ Hợp & Mạch Tuần Tự

### 1. Mạch Tổ hợp (Combinational Circuits)
Ngõ ra chỉ phụ thuộc ngõ vào hiện tại:
- **Half Adder (HA)**: $S = x \oplus y,\ C = x \cdot y$.
- **Full Adder (FA)**: $S = A \oplus B \oplus C_{in},\ C_{out} = AB + C_{in}(A \oplus B)$.
- **Carry Ripple Adder (RCA)**: Ghép nối tiếp $n$ FA; $C_n$ trễ $2n+1$ tầng cổng $\to$ tạo **Critical path** dài.
- **Carry Look-Ahead (CLA) Adder**: Dùng $g_i = A_i B_i$ (Generate) và $p_i = A_i + B_i$ (Propagate) với $C_{i+1} = g_i + p_i C_i$ để tính song song carry (độ trễ ~4 tầng cổng, nhưng fan-in tăng mạnh khi $n$ lớn).
- **Adder/Subtractor & Overflow**: Dùng tín hiệu $\overline{Add}/Sub$ qua cổng XOR vào $B$ và nối vào $C_0$; phát hiện tràn số có dấu bằng $\text{Overflow} = C_{n-1} \oplus C_n$.
- **Decoder ($n$-to-$2^n$)**: Chuyển mã nhị phân sang one-hot.
- **Encoder ($2^n$-to-$n$)**: Ngược với Decoder (mã hóa ưu tiên).
- **MUX / DEMUX & Khai triển Shannon**:
  $$f(w_1, w_2, \dots, w_n) = \overline{w_1}\cdot f(0, w_2, \dots, w_n) + w_1\cdot f(1, w_2, \dots, w_n)$$
- **Comparator**: So sánh bằng bằng XNOR/AND, xuất `gt`, `eq`, `lt`.

### 2. Latches, Flip-Flops, Bộ đếm & Thanh ghi
- **Latches (nhạy mức)**: S-R Latch (`S=R=1` cấm dùng), S-R Latch có Enable `C`, D Latch (transparent khi `C=1`).
- **Flip-Flops (nhạy cạnh)**: D-FF (Master-Slave hoặc Edge-triggered), D-FF có `EN`, `PR` (Preset), `CLR` (Clear) bất đồng bộ.
  - **Phương trình đặc trưng**:
    - D-FF: $Q_{\text{next}} = D$
    - T-FF: $Q_{\text{next}} = T \oplus Q$
    - SR-FF: $Q_{\text{next}} = S + R'Q$ ($S=R=1$ cấm)
    - JK-FF: $Q_{\text{next}} = JQ' + K'Q$
- **Bộ đếm Bất đồng bộ (Ripple Counter)**: FF trước kích clock FF sau $\to$ giới hạn $T_{\text{clock}} \ge N \times t_{pd}$, $F_{\max} = \frac{1}{N \times t_{pd}}$. MOD-$X$ cần $N$ sao cho $2^N \ge X$.
- **Bộ đếm Đồng bộ (Synchronous Counter)**: Chung xung `CLK` $\to$ tốc độ cao, thiết kế được chuỗi đếm bất kỳ qua 6 bước (tìm $N$ FF $\to$ đồ thị trạng thái $\to$ bảng trạng thái $\to$ bảng kích $\to$ K-map $\to$ vẽ mạch).
- **Thanh ghi**: SISO, PISO, SIPO, Parallel Register (`load`).

---

## Buổi 3: Mạch Tuần Tự Nâng Cao (Timing & FSM)

### 1. Thông số Clock & Timing
- **Period ($T$)**, **Frequency ($f = 1/T$)**, **Clock width**, **Duty cycle**.
- **Setup time ($t_{\text{setup}}$)**: Thời gian dữ liệu phải ổn định **trước** cạnh clock.
- **Hold time ($t_{\text{hold}}$)**: Thời gian dữ liệu phải giữ ổn định **sau** cạnh clock.
- **Lý do dùng Flip-Flop thay Latch**: Latch nhạy mức gây lỗi dịch xuyên tầng (*erroneous shifting*) trong suốt khoảng `CLK=1`; FF nhạy cạnh đảm bảo mỗi chu kỳ chỉ dịch 1 tầng.

### 2. Máy trạng thái hữu hạn (FSM)
Định nghĩa $\langle S, I, O, f, h \rangle$:
- **Moore FSM**: $h: S \to O$ (ngõ ra chỉ phụ thuộc trạng thái hiện tại).
- **Mealy FSM**: $h: S \times I \to O$ (ngõ ra phụ thuộc trạng thái hiện tại và ngõ vào).
- **Cấu trúc 3 khối**: `Next State Logic` $\to$ `State Register` $\to$ `Output Logic`.

### 3. Tối thiểu hóa & Mã hóa Trạng thái
- **Tối thiểu hóa trạng thái**: Hai trạng thái tương đương nếu với mọi ngõ vào đều cho cùng ngõ ra và cùng chuyển tới trạng thái kế tiếp tương đương. Thực hiện bằng **State Partition** hoặc **Implication Table**.
- **Mã hóa trạng thái**:
  1. **Minimum-bit-change**: Giảm tổng số bit đổi khi chuyển trạng thái.
  2. **Prioritized adjacency**: Gán mã liền kề (khác 1 bit) ưu tiên: (1) cùng next-state, (2) cùng nguồn, (3) cùng ngõ ra.
  3. **One-hot encoding**: $N$ FF cho $N$ trạng thái (chỉ 1 bit = `1`), giải mã nhanh nhưng tốn FF.

---

## Buổi 4: Khối Lưu Trữ, Parallel Datapath & Control Unit

- **Các khối nhớ**: Register, Parallel-load Register, Shift Register, **SRwPL** (Shift Register with Parallel Load, 2-bit điều khiển $S_1 S_0$: `00` giữ, `01` nạp, `10` dịch trái, `11` dịch phải), Counter, **Register File** ($2^m \times n$ bit, truy xuất nhanh), **RAM** (mở rộng bề rộng từ bằng tách bus data; mở rộng số từ bằng Decoder trên bit địa chỉ cao), **Stack (LIFO)** và **Queue (FIFO)** (xây bằng SRwPL hoặc RAM + 2 con trỏ).
- **Các kiến trúc Datapath**:
  - **Simple Datapath (1 Accumulator)**: Điều khiển bằng control word 9-bit.
  - **Advanced Datapath**: Dùng Register File 3-port (`8 x m`, 1 Write + 2 Read) + ALU + Shifter + Tristate (`OE`), điều khiển bằng control word 20-bit.
  - **Parallel Datapath** & **Custom Datapath**: Nhiều bus và đơn vị chức năng song song; thêm latch đầu vào/ra ở các khối chức năng.
- **Control Unit phức tạp**: Khi số trạng thái lớn, dùng **Control Unit dạng Counter** hoặc **Incrementer + Push-down Stack** (hỗ trợ vòng lặp/chương trình con).

---

## Buổi 5: Đặc Tả Register-Transfer (FSMD & ASM Chart)

- **Mô hình FSMD**: Mở rộng FSM bằng tập biến Datapath $V$, tách $I = I_C \times I_D$, $O = O_C \times O_D$, phân rã hàm chuyển trạng thái thành $f_C$ (Control) và $f_D$ (Datapath), hàm ngõ ra thành $h_C$ và $h_D$.
- **Biểu đồ ASM (Algorithmic-State-Machine Chart)**: Tương đương hoàn toàn với State-action table, gồm 4 thành phần:
  1. **State box** (chữ nhật): Gán vô điều kiện trong trạng thái.
  2. **Decision box** (hình thoi): Rẽ nhánh theo điều kiện.
  3. **Conditional output box** (bo tròn/oval): Gán có điều kiện theo nhánh quyết định.
  4. **ASM block**: 1 State box + mạng Decision/Conditional output dẫn tới các State box kế tiếp (không được tạo vòng lặp tổ hợp khép kín không qua State box).
- **Bài toán Ones-Counter**: Thiết kế cùng bài toán đếm bit `1` bằng Moore FSMD tốn **6 trạng thái** (`S0..S5`), chuyển sang Mealy ASM giảm còn **4 trạng thái** (`S0..S3`, 2 FF).

---

## Buổi 6: Tối Ưu Hóa Thiết Kế (Design Optimization)

Minh họa trên bài toán **Square-Root Approximation (SRA)**:
$$\sqrt{a^2 + b^2} \approx \max(((1 - 0.125)x + 0.5y), x), \quad x = \max(a,b),\ y = \min(a,b)$$

1. **Register Sharing (Variable Merging)**: Hai biến có **lifetime** (từ write state đầu tiên đến read state cuối cùng) không chồng lấn có thể dùng chung 1 thanh ghi.
   - **Left-Edge Algorithm**: Sắp xếp theo write state tăng dần (cùng write state ưu tiên lifetime dài hơn), gán lần lượt các biến không chồng lấn vào từng thanh ghi.
   - **Graph-Partitioning Algorithm**: Dựng *Compatibility Graph* (cạnh nét đứt = chồng lấn lifetime; cạnh nét liền = dùng chung nguồn `s` hoặc đích `d` cho cùng functional unit) $\to$ gộp cặp có trọng số `(s/d)` cao nhất để tiết kiệm Selector.
2. **Functional-Unit Sharing (Operator Merging)**: Gom các phép toán không thực thi đồng thời (không nối cạnh nét đứt) dựa trên độ tương đồng cấu trúc và tiết kiệm kết nối datapath (vd gộp `|b|/min/+/-` thành `AU1` và `|a|/max` thành `AU2`).
3. **Bus Sharing (Connection Merging)**: Gom các kết nối không dùng đồng thời (hoặc xuất phát từ cùng một nguồn) vào chung tri-state bus để giảm số dây.
4. **Register Merging**: Gom các thanh ghi không truy xuất chồng lấn vào chung **Register File**.

---

## Buổi 7: Pipelining Design, STA & Scheduling

- **Chaining vs. Multicycling**:
  - *Chaining*: Nối nhiều phép toán trong 1 state $\to$ giảm số state, tăng critical path.
  - *Multicycling*: Chia phép toán qua nhiều chu kỳ clock $\to$ giảm critical path, tăng $f_{\max}$.
- **Static Timing Analysis (STA)**:
  $$\text{Data Arrival Time} = \text{Clock-to-Q} + \text{Combinational Delay} + \text{Routing Delay}$$
  $$\text{Data Required Time} = \text{Clock Period} - \text{Setup Time} - \text{Skew}$$
  $$\text{Slack} = \text{Data Required Time} - \text{Data Arrival Time}$$
  Đạt timing khi $\text{Slack} \ge 0$; vi phạm khi $\text{Slack} < 0$. (Ví dụ chia pipeline 2 tầng giảm chu kỳ từ $12.4\text{ ns}$ xuống $6.4\text{ ns}$, tăng throughput từ $80\text{ M}$ lên $156\text{ M Data/s}$).
- **3 cấp độ Pipeline**: Unit Pipelining (chèn latch trong ALU), Datapath Pipelining (chèn thanh ghi giữa các tầng AU), và **Pipelined FSMD** (khi thêm Status Register hoặc Control Register phải chèn thêm state trễ vào ASM Chart).
- **Scheduling (Lập lịch từ CDFG $\to$ ASM)**:
  - **ASAP** (sớm nhất) và **ALAP** (trễ nhất); $\text{Mobility} = \text{ALAP} - \text{ASAP}$.
  - **Resource-Constrained (RC)**: Ưu tiên lập lịch các phép toán có `mobility` nhỏ nhất trước trong giới hạn tài nguyên phần cứng.
  - **Time-Constrained (TC / Force-Directed)**: Tính phân bố xác suất $\frac{1}{\text{mobility}+1}$ và chọn phép toán có `maximum gain` (giảm đỉnh tải giữa các state) hoặc `minimum loss`.

---

## Buổi 8: Thiết Kế Bộ Xử Lý Đơn Giản Dạng Sơ Đồ Khối

Xây dựng bộ xử lý 16-bit thực hiện biểu thức dạng $2I_3 + 1I_2 - 7I_1 + 3I_0$ (và biến thể $2I_3 + 2I_2 - 6I_1 + 1I_0$ trên Quartus II):
- **Datapath**: `Mux2_1_16` + `RF8x16b` (8 thanh ghi 16-bit, 1 cổng ghi `WA`, 2 cổng đọc `RAA, RAB` dùng tri-state) + `ALU` 16-bit (`ADD, SUB, AND, OR, XOR, NAND, NOP`) + `LSF16b` (Left Shifter) + `Output Register` (`OE`).
- **Quy đổi nhân hằng số thành dịch bit + cộng/trừ**: $3I_0 = I_0 + (I_0 \ll 1)$; $7I_1 = I_1 + (I_1 \ll 1) + (I_1 \ll 2)$; $2I_3 = I_3 \ll 1$.
- **Controller (Moore FSM)**: 3 khối `Next State` $\to$ `Current State (4 D-FF)` $\to$ `Output Logic` giải mã ra toàn bộ tín hiệu điều khiển (`IE, WE, RE, WA, RAA, RAB, Opcode, S, OE`).

---

# PHẦN II: VERILOG HDL, VERIFICATION & TRIỂN KHAI FPGA (BUỔI 9 – BUỔI 14)

## Buổi 9: Nhập Môn HDL & Cú Pháp Verilog Cơ Bản

- **Tư duy phần cứng**: HDL mô tả cấu trúc và hành vi phần cứng chạy song song, không phải code tuần tự như C.
- **CAD/EDA Flow**:
  - *ASIC*: Spec $\to$ HDL $\to$ Pre-synthesis Sim (chưa xét trễ/setup/hold) $\to$ Synthesis $\to$ Place & Route $\to$ Timing Analysis $\to$ Post-synthesis Sim $\to$ Layout.
  - *FPGA*: HDL $\to$ Synthesize $\to$ Netlist $\to$ Map $\to$ Place & Route $\to$ Bitstream.
- **Quy tắc cú pháp**:
  - **Identifiers**: Không bắt đầu bằng số hoặc `$`; phân biệt hoa/thường.
  - **Số**: `[size]'[base][number]` (`d, b, o, h`). Số âm đặt dấu `-` **trước size**: `-6'd3` (hợp lệ), `8'd-4` (**bất hợp pháp**). Số có dấu thêm `s`: `-6'sd9`.
  - **Value set**: `0, 1, X, Z`.
  - **Nets (`wire`, `tri`, `wand`, `wor`)** vs **Registers (`reg`, `integer`, `real`, `time`)**: `net` dùng nối dây và `assign` (không gán trong `always`/`initial`); `reg` dùng trong khối thủ tục.
  - **Module Port Rules**:
    - `input`: bên trong bắt buộc là `net` (`wire`).
    - `output`: bên ngoài bắt buộc là `net`; bên trong có thể là `reg` hoặc `net`.
    - `inout`: cả trong và ngoài bắt buộc là `net`.
  - **Signed**: Thuộc tính `signed` **không tự truyền qua ranh giới module**, phải khai báo lại ở từng module.
  - **`parameter` vs `localparam`**: `parameter` có thể override khi instantiate (`#(.WIDTH(16))`), `localparam` là hằng số nội bộ không thể override.
  - **Compiler directives**: `` `define ``, `` `include ``, `` `timescale 1ns/1ps ``, `` `default_nettype none ``.

## Buổi 10: Thiết Kế Phân Cấp, Module, Primitive Gates & Structural Model

- **Top-Down vs Bottom-Up**: Thực tế kết hợp **Top-Down** (chia kiến trúc, định nghĩa giao diện) + **Bottom-Up** (tái sử dụng IP có sẵn).
- **`generate ... endgenerate` + `genvar`**: Khởi tạo hàng loạt instance bằng vòng lặp `for` có nhãn `begin : label`.
- **Primitive Gates**: `and, nand, or, nor, xor, xnor, buf, not, bufif0, bufif1, notif0, notif1`. Cổng `output` luôn đứng đầu danh sách tham số; có thể bỏ qua tên instance và hỗ trợ mảng instance (`nand n_gate[7:0](OUT, IN1, IN2);`).
- **Structural Model**: Mô tả mạch dạng netlist văn bản (từ Mux, Decoder, Full Adder đến D-Latch, Master-Slave D-FF và Up-Counter 3-bit).

## Buổi 11: Behavioral Model

- **Toán tử**: Lưu ý phân biệt `==` / `!=` với **`===` / `!==`** (so sánh cả `X`, `Z` trong testbench), phép rút gọn (`&a`, `^a`), và dịch số học `>>>` (giữ bit dấu cho `signed`).
- **`begin...end`** (tuần tự) vs **`fork...join`** (song song trong mô phỏng).
- **Continuous Assignment (`assign`)**: Mô tả mạch tổ hợp, LHS phải là `wire`. Tránh 5 lỗi: gán cho `reg`, multiple drivers, sai độ rộng bit, vòng lặp tổ hợp (`assign a = a & b;`), đặt `assign` trong `always`.
- **Procedural Blocks**: `initial` (chạy 1 lần tại `t=0`, không tổng hợp được) và `always` (`always @(*)` cho tổ hợp, `always @(posedge clk)` cho tuần tự). Vòng lặp `for` tổng hợp được nếu tĩnh/hữu hạn (không có `++`, viết `i = i + 1`); `while` không tổng hợp được.
- **Quy tắc vàng Blocking (`=`) vs Non-blocking (`<=`)**:
  - Dùng **`=` (Blocking)** trong mạch tổ hợp `always @(*)`.
  - Dùng **`<=` (Non-blocking)** trong mạch tuần tự `always @(posedge clk)` để các FF cập nhật đồng thời, không phụ thuộc thứ tự viết lệnh.
- **Lỗi Latch (`RTL_LATCH`)**: Xảy ra trong `always @(*)` khi `if-else` hoặc `case` thiếu nhánh `else` / `default`, khiến biến không được gán giá trị ở mọi trường hợp.

## Buổi 12: Thiết Kế FSM bằng Verilog

- **2 cách viết FSM**:
  - *Method 1 (Khuyên dùng)*: Tách riêng `always @(*)` (Next-State), `always @(posedge clk)` (State Register), và `assign`/`always @(*)` (Output Logic).
  - *Method 2*: Gộp Next-State và State Register trong 1 khối `always @(posedge clk)`.
- **Ví dụ mẫu**: Bộ dò chuỗi `101` (Moore 4 trạng thái vs Mealy 3 trạng thái) và Bộ điều khiển máy bán hàng tự động (4 trạng thái `0–150` yên).
- **Altera FSM Guidelines**: Luôn có `default` và gán giá trị mặc định cho output; tách datapath/phép toán dùng chung ra ngoài FSM; dùng reset đơn giản để công cụ nhận diện và tối ưu FSM chính xác.

## Buổi 13: Task – Function, Testbench & Verification

- **Function vs Task**:
  - *Function*: Thực thi trong 0 thời gian, **không** chứa `#`/`@`/`wait`, tối thiểu 1 `input`, không có `output`/`inout`, trả về 1 giá trị qua tên hàm, **tổng hợp được** (tổ hợp).
  - *Task*: Có thể chứa timing control (`#`, `@`, `wait`), số lượng `input`/`output`/`inout` tùy ý, không tổng hợp được nếu có timing control.
  - Từ khóa `automatic` cho phép tạo biến cục bộ riêng mỗi lần gọi.
- **3 nhóm Test Vectors bắt buộc**:
  1. **Typical cases** (trường hợp thông thường).
  2. **All possible state transitions** (phủ toàn bộ Ma trận chuyển trạng thái).
  3. **Corner cases** (giá trị biên `0x00`, `0xFF`, tràn số, làm tròn, chuỗi bit 1 liên tiếp).
- **Timing Check (`specify ... endspecify`)**: `$setup`, `$hold`, `$width`, `$period`, `$skew`.

## Buổi 14: Vi Xử Lý 16-bit & Giao Tiếp UART trên FPGA

- **Thiết kế hoàn chỉnh vi xử lý $2I_3 + 1I_2 - 7I_1 + 3I_0$** bằng Verilog phân cấp: `mux2to1`, `rf8x16b` (`dcd3to8` + `rfc16b`), `alu`, `leftshifter`, `output_reg`, và `Controller` 15 trạng thái (`S0–S14`) tối ưu hóa bằng K-map.
- **Giao thức UART 115200-8N1**: 2 dây `TX`/`RX`, khung `[Start(0) -> 8 Data (LSB first) -> Stop(1)]`, sai số baud cho phép ~10%. Với clock `25 MHz`, `CLKS_PER_BIT = 25,000,000 / 115,200 = 217`.
- **Quy trình Vivado Block Design trên ZCU102 (`xczu9_0`)**: Package IP (`top_module_v1_0`) $\to$ `Create Block Design` $\to$ thêm `Clocking Wizard` (`25 MHz` từ `user si570 sysclk`) + `top_module_0` $\to$ `Make External` chân UART $\to$ `Run Connection Automation` $\to$ `Create HDL Wrapper` $\to$ `Generate Bitstream` $\to$ `Program Device` $\to$ kiểm thử bằng script Python `uart.py`.

---

# PHẦN III: PHÂN TÍCH MÃ NGUỒN VERILOG & C THỰC CHIẾN

### 1. `Buoi_7/RTL` — So sánh Chained vs Pipelined & Timing Wrapper
- Tính biểu thức số học 32-bit `(((((a + b) >> 2) - c) << 4) + d) >>> 3 - e) >> 1`.
- `chained_unit.v`: Toàn bộ 8 phép toán nằm trên 1 đường tổ hợp duy nhất.
- `pipeline_unit.v`: Chia làm **3 tầng thanh ghi** (Stage 1 tính nửa đầu, Stage 2 đồng bộ `d_r2`, `e_r2` và tính nửa sau, Stage 3 chốt `y_out`).
- `chained_unit_timing.v` & `pipelined_unit_timing.v`: Bọc thanh ghi đầu vào để cô lập timing IO khi đo $F_{\max}$ trên FPGA.

### 2. `UART_Verilog` — Bộ Thu/Phát UART Độc Lập
- `transmitter.v` & `receiver.v`: Cấu hình `CLKS_PER_BIT = 217` (25 MHz, 115200 baud), FSM 5 trạng thái (`s_IDLE`, `s_START_BIT`, `s_DATA_BITS`, `s_STOP_BIT`, `s_CLEANUP`).
- `receiver.v` dùng **double-flop synchronizer** (`Rx_Data_R_r`, `Rx_Data_r`) chống metastability và lấy mẫu tại điểm giữa bit `(CLKS_PER_BIT - 1)/2` ở trạng thái Start để lọc nhiễu glitch.

### 3. `Buoi_15` — Hệ thống Nhân Ma trận – Vector ($Y = A \times X$) qua UART
- **C Golden Model (`Buoi_15/C_Code_MatrixVector`)**:
  - `Matrix_Multiplication.c`: Tính chuẩn $Y = A \times X$ với `int` và bão hòa về `[-128, 127]`.
  - `Architectural_Modeling.c`: **Bit-accurate hardware model** mô phỏng chính xác 4-lane MAC 8-bit có dấu (cắt `int16_t` về `int8_t` sau mỗi phép nhân và giữ nguyên tràn 8-bit khi cộng dồn).
- **RTL (`Buoi_15/RTL`)**: `MVM_Top` (`Top.v`) kết nối `receiver` $\to$ `MVM_Core` $\to$ `transmitter`:
  - `Data_Decoder`: Phát hiện magic reset `0xAA`×4, đọc kích thước $n$ ($N = 2^n$, $n \in [2..7]$), nạp tuần tự Vector $X$ và Ma trận $A$, phát `Start_out`. *(Lưu ý: file gốc có bug nhỏ ở dòng 145 gán nhầm `X_Addra_Inc_r` thay vì `A_Addra_Inc_r`, và `Buoi_15/RTL/receiver.v` chưa bỏ comment `assign Rx_DV_out`/`Rx_Byte_out`)*.
  - `Matrix_A_Memory_Cluster` & `Vector_X_Memory_Cluster`: Cụm **4 bank `Dual_Port_RAM`** — Port A ghi tuần tự (2 LSB địa chỉ chọn bank), Port B đọc song song **4 phần tử/chu kỳ**.
  - `ALU`: MAC 4-lane 8-bit có dấu, cắt `{mult[15], mult[6:0]}` khớp với mô hình C, cộng cây 2 tầng và tích lũy theo `New_Row_in`/`End_Row_in`.
  - `FSM_Controller`: FSM 4 trạng thái (`S_IDLE` $\to$ `S_LOAD` $\to$ `S_EXE` $\to$ `S_SEND`) điều phối tính toán và bắt tay gửi Vector $Y$ qua UART TX.
- **Testbench (`Buoi_15/TB`)**: Đầy đủ self-checking testbench và file I/O verification (`TB_ALU`, `TB_Data_Decoder`, `TB_FSM_Controller`, `TB_Matrix_A/Vector_X/Vector_Y`).

### 4. `Code_Mau_Verilog` — 5 Dự Án Mẫu
1. **`AES128` (`AES_TOP`, `KeyExpansion`, `Cipher`)**: Mã hóa khối 128-bit lặp 11 chu kỳ (`ROUND0`, `ROUND1to9`, `ROUND10`), dùng các khối tổ hợp `AddRoundKey`, `SubByte` (16 S-box), `ShiftRow`, `MixColumn` (64 khối nhân $GF(2^8)$ với đa thức `8'h1B`). *(Lưu ý code mẫu có vài sai khác nhỏ ở `KeyExpansion`/`RotWord`/`RoundConst` so với chuẩn AES).*
2. **`MAC` (`Multiply_Accumulate`)**: Tính $Y = A \times X + B$ dạng số thực dấu phẩy tĩnh **Q15.16** (32-bit, nhân ra 64-bit Q30.32 lấy lát `[47:16]`), FSM 3 trạng thái `IDLE` $\to$ `EXECUTE` $\to$ `WAIT_DONE`, kèm `TB_MAC` kiểm tra sai số `< 0.001`.
3. **`Matrix_Multiplication` (AXI4-Full IP)**: Bộ gia tốc nhân ma trận-vector **8-lane 16-bit fixed-point** (bus 128-bit) đóng gói thành AXI4-Full Slave (`MY_IP` $\to$ `AXI4_Mapping` $\to$ `Matrix_Vector_Multiplication` + `PMAU` pipeline 2 tầng + 24 khối `Dual_Port_BRAM` + ILA debug).
4. **`Median_Filter` (`median_filter_unit`, `bubble_sort_unit`)**: Bộ lọc trung vị ảnh xám $3 \times 3$ (tối đa $512 \times 512$, zero-padding tại biên) dùng Bubble Sort. **Chú ý:** Đây là bài tập **cố tình cài sẵn lỗi** (7 lỗi trong `median_filter_unit.v` và 3 lỗi trong `bubble_sort_unit.v`) để học viên thực hành debug.
5. **`SHA256` (`SHA256_TOP`, `Message_Expansion`, `Message_Compression`)**: Hàm nén SHA-256 cho block 512-bit trong 65 chu kỳ (kèm C reference `sha256.c`). `Message_Expansion` dùng **thanh ghi dịch 16 word** thay cho mảng 64 word để tiết kiệm tài nguyên phần cứng.

---

# PHẦN IV: BÀI TẬP, HƯỚNG DẪN CÔNG CỤ & ĐỀ TÀI TỐT NGHIỆP

### 1. Bài tập Buổi 1–8 (`Bai_Tap/Buoi_1-8/Bài Tập.docx` — Quartus / LogiSim)
- **Thiết kế bộ nhớ**: Thanh ghi dịch phải 4-bit (1-bit I/O); thanh ghi đa dụng 4-bit (dịch/xoay trái-phải, nạp song song); thanh ghi dịch phải 0/1/2/3 vị trí; bộ đếm lên +2; bộ đếm lên +2 / xuống -1; bộ đếm chuỗi `0, 3, 6, 9, 12, 15, ...`; Register File 4×8-bit (2 Write + 2 Read); RAM 32×8 đọc/ghi 8/16/32-bit.
- **Thiết kế FSM**: Phân tích biểu thức FF/output/bảng chuyển trạng thái; reset đồng bộ mức thấp cho JK-FF và T-FF; chuyển đổi D-FF sang JK/T/SR-FF; đếm 4 mùa (Moore & Mealy); đếm số bit `1` / `0` liên tục; bộ phát hiện chuỗi 4 chữ số cuối MSSV.

### 2. Bài tập Buổi 9–13 (`Bai_Tap/Buoi_9-13/Bài Tập.docx` — Vivado 2022.2)
Thiết kế và mô phỏng dạng sóng trên Vivado 2022.2: UART TX/RX `115200`, Dual-port SRAM, FIFO, Nhân 2 ma trận `4x4`, Bộ lọc FIR, Median Filter, CPU RISC 32-bit cơ bản, Lớp tích chập CNN, SHA-256, AES-128.

### 3. Hướng dẫn Công cụ (Tutorials)
- **Quartus II (Cyclone II `EP2C70F896C6` / Kit DE2-70)**: Tạo project (tên Top-Level Entity trùng khít file chính) $\to$ vẽ `.bdf` / tạo Symbol phân cấp / dùng `MegaWizard` tạo RAM $\to$ `Start Compilation` (`Ctrl+L`) $\to$ tạo `.vwf` (`Node Finder -> Pins: all`) $\to$ `Start Simulation` (`Ctrl+I`).
- **Xilinx Vivado 2022.2**: Yêu cầu RAM $\ge 16\text{ GB}$ (khuyên 32 GB), ổ trống $\ge 100\text{ GB}$, nạp file `.lic`. Tạo **RTL Project** $\to$ chọn board (vd `ZCU102`) $\to$ Add Design Sources (tích *Copy sources into project*) $\to$ xem `Open Elaborated Design -> Schematic` $\to$ Add Simulation Sources và **Set as Top** cho testbench $\to$ `Run Behavioral Simulation` (`Restart` / `Relaunch Simulation`).

### 4. Danh sách Đề tài Tốt nghiệp (`De_tai_Tot_nghiep_Khoa_Vi_mach_Co_ban.xlsx`)
Triển khai phần cứng trên FPGA **ZCU102 / TySOM-3A** với các đề tài:
1. Hàm băm **SHA-256**
2. **FIR Filter**
3. Bộ mã hóa **AES-128**
4. **FFT** (Fast Fourier Transform)
5. **CNN nhỏ (LeNet-5 cho MNIST)**
6. Bộ lọc nhiễu ảnh **Median Filter**
7. **Đánh cờ Caro** trên FPGA (hoặc đề tài tự chọn)
