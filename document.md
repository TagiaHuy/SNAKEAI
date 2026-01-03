Đây là bản **Tài liệu Kỹ thuật (Technical Documentation)** chi tiết cho dự án AI chơi game Rắn săn mồi (Snake AI) sử dụng phương pháp Học tăng cường (Reinforcement Learning).

---

# TÀI LIỆU KỸ THUẬT: SNAKE AI ENGINE

**Phương pháp:** Deep Q-Learning (DQN)
**Ngôn ngữ:** Python (Pygame, PyTorch)

---

## 1. Kiến trúc hệ thống (System Architecture)

Dự án được xây dựng dựa trên mô hình tương tác giữa **Agent** (AI) và **Environment** (Game).

* **Environment (SnakeGameAI):** Quản lý logic game, hiển thị đồ họa và phản hồi kết quả.
* **Agent:** Đóng vai trò là bộ não, thu thập dữ liệu và đưa ra quyết định dựa trên mô hình học máy.
* **Model (Linear Q-Net):** Mạng thần kinh nhân tạo dự đoán giá trị kỳ vọng (Q-value) cho mỗi hành động.

---

## 2. Mô tả các thành phần chi tiết

### 2.1. Không gian trạng thái (State Space) - Đầu vào của AI

AI không nhìn toàn bộ màn hình pixel mà nhận một vector gồm **11 giá trị nhị phân** ( hoặc ):

| Nhóm thông tin | Số lượng | Mô tả |
| --- | --- | --- |
| **Danger** (Nguy hiểm) | 3 | Kiểm tra phía trước, bên trái, bên phải có vật cản (tường/thân) hay không. |
| **Direction** (Hướng đi) | 4 | Hướng hiện tại của rắn: Trái, Phải, Lên, Xuống (One-hot encoding). |
| **Food Location** (Mồi) | 4 | Vị trí quả táo tương đối so với đầu rắn (Trên, Dưới, Trái, Phải). |

### 2.2. Không gian hành động (Action Space) - Đầu ra của AI

Thay vì dùng tọa độ tuyệt đối, AI chọn 1 trong 3 hành động tương đối:

* `[1, 0, 0]`: **Đi thẳng** (Keep Straight)
* `[0, 1, 0]`: **Rẽ phải** (Right Turn)
* `[0, 0, 1]`: **Rẽ trái** (Left Turn)

### 2.3. Hệ thống phần thưởng (Reward System)

Hệ thống này định hướng hành vi cho Agent:

* **Ăn táo:** 
* **Va chạm (Game Over):** 
* **Mỗi bước di chuyển:**  (hoặc  để tối ưu đường đi ngắn nhất).

---

## 3. Cấu trúc Mạng thần kinh (Neural Network)

Sử dụng một mạng MLP (Multi-layer Perceptron) đơn giản nhưng hiệu quả:

1. **Input Layer:** 11 nơ-ron (tương ứng 11 trạng thái).
2. **Hidden Layer:** 256 nơ-ron (sử dụng hàm kích hoạt **ReLU** để xử lý tính phi tuyến).
3. **Output Layer:** 3 nơ-ron (dự đoán Q-value cho Thẳng, Phải, Trái).

---

## 4. Thuật toán huấn luyện (Training Logic)

### 4.1. Công thức Q-Learning cơ bản

Sử dụng phương trình Bellman để cập nhật giá trị dự đoán:



Trong đó:

* : Phần thưởng hiện tại.
*  (Gamma): Hệ số chiết khấu (thường là ), giúp AI coi trọng phần thưởng trong tương lai.
* : Giá trị dự đoán tốt nhất cho trạng thái kế tiếp.

### 4.2. Cơ chế Experience Replay (Bộ nhớ đệm)

Agent lưu trữ khoảng  bước đi gần nhất vào một hàng đợi (`deque`). Sau mỗi bước, nó lấy ngẫu nhiên một mẫu (`Batch`) gồm  bước để huấn luyện lại mạng thần kinh. Điều này giúp AI không bị "học vẹt" theo trình tự thời gian.

---

## 5. Quy trình thực hiện (Workflow)

1. **Reset Game:** Đưa rắn về vị trí trung tâm, reset điểm số.
2. **Get State:** Lấy 11 thông số môi trường.
3. **Get Action:** * Sử dụng **Epsilon Greedy**: Khi mới bắt đầu, AI ưu tiên chọn hành động ngẫu nhiên để khám phá. Khi đã chơi nhiều, AI chuyển dần sang sử dụng dự đoán từ Model.
4. **Perform Move:** Thực hiện hành động trong Pygame.
5. **Train:** Tính toán Loss (sai số giữa giá trị dự đoán và giá trị thực tế theo Bellman) và dùng **Adam Optimizer** để cập nhật trọng số.

