# Câu lệnh Google Flow cho 8 đoạn video "Biển vô cực – bình minh"

Video gốc dài 60 giây, có 3 cảnh quay flycam. Đã cắt thành 8 đoạn, mỗi đoạn từ 7 đến 9 giây (thư mục `doan_goc/`).

| Đoạn | Thời gian gốc | Nội dung |
|---|---|---|
| 01 | 0:00–0:07 | Flycam phía sau, cặp đôi nắm tay đi trên bãi nước gương, có đường chân trời |
| 02 | 0:07–0:14 | Cặp đôi giang tay, bước đi tiếp |
| 03 | 0:14–0:21 | Chàng bế nàng xoay vòng, có hiệu ứng trái tim (từ giây 0:20 chuyển cảnh mờ dần) |
| 04 | 0:21–0:28 | Flycam nhìn từ trên xuống, cặp đôi nắm tay chạy, mây phản chiếu dưới nước |
| 05 | 0:28–0:35 | Flycam bay lùi xa dần, cặp đôi nhỏ dần |
| 06 | 0:35–0:43 | Góc rộng có chân trời, hai người chạy lại gần nhau |
| 07 | 0:43–0:51 | Hai người nắm tay xoay vòng |
| 08 | 0:51–1:00 | Flycam bay lại gần, hai người xoay vòng |

## Cách làm trong Flow
1. Vào labs.google/flow, tạo project, chọn chế độ chỉnh sửa video có sẵn (Edit / Video to Video, hoặc Frames to Video nếu bản Flow của bạn chưa sửa được video trực tiếp).
2. Tải lên từng file trong `doan_goc/`, dán câu lệnh chung và thêm câu riêng của đoạn đó.
3. Giữ tỉ lệ khung 16:9. Mỗi đoạn tạo 2–4 bản để chọn bản giữ người đẹp và tự nhiên nhất.

### Câu lệnh chung (dán vào mọi đoạn)
```
Keep the exact same couple, faces, clothes (man: white t-shirt, orange shorts; woman: white floral dress), poses, movements and drone camera motion. Only change the sky and the light: transform the dull grey overcast sky into a breathtaking golden sunrise over an infinity mirror beach. Warm orange, peach and soft pink clouds glowing near the horizon, a bright golden sun just above the sea line, clear gradient from soft blue at the top to warm gold at the horizon. The wet sand is a perfect mirror that reflects the colorful sunrise sky and clouds. Soft warm rim light on the couple, gentle lens flare, cinematic color grading, high dynamic range, romantic pre-wedding film look, realistic, 4K detail. No new people, no text, no change to the couple's identity.
```

### Câu thêm cho từng đoạn
- **Đoạn 01–02:** `Sun rising slightly to the right of the couple on the horizon, long golden reflection path on the water toward the camera.`
- **Đoạn 03:** `Keep the floating heart overlay effect. Backlit golden glow around the couple while he lifts and spins her.`
- **Đoạn 04–05:** `Top-down drone view: the water reflects pink and golden sunrise clouds; warm sunlight on the couple, long soft shadows and colorful reflections under their feet.`
- **Đoạn 06–08:** `Wide view with the horizon at one third of the frame, large glowing sunrise with rays through the clouds, the whole mirror beach shimmering gold and pink.`

## Câu lệnh tiếng Việt (nếu muốn nhập tiếng Việt)
```
Giữ nguyên cặp đôi, khuôn mặt, trang phục, động tác và chuyển động flycam. Chỉ thay bầu trời xám thành bình minh rực rỡ trên biển vô cực: mây cam, hồng đào phát sáng gần chân trời, mặt trời vàng vừa nhô lên khỏi mặt biển, trời chuyển từ xanh nhạt phía trên sang vàng ấm ở chân trời. Mặt cát ướt phản chiếu như gương toàn bộ bầu trời bình minh. Ánh sáng ấm viền quanh cặp đôi, màu điện ảnh, phong cách phim cưới lãng mạn, chân thực. Không thêm người, không thêm chữ.
```

## Ghép lại sau khi sửa
Đặt các đoạn đã sửa theo thứ tự 01 → 08 trên Flow Scenebuilder hoặc CapCut, rồi gắn lại nhạc gốc. Nên dùng nhạc gốc vì AI có thể làm thay đổi âm thanh của từng đoạn.
