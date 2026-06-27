# Lão BTC Control OS V1.0.0

Manual Futures + Spot Accumulation PWA cho BTC.

App này giúp người dùng mở nhanh trên điện thoại/desktop, bấm **Cập nhật giá BTC**, sau đó xem:

- BTC Spot Live và BTC-USDT-SWAP live từ OKX public market data.
- Phiếu futures tham khảo cho LONG và SHORT.
- Win Proxy / Setup Quality %, không phải tỷ lệ thắng thật.
- Entry limit, TP, SL, TP/SL quy ra USDT theo notional và leverage người dùng nhập.
- Thang treo mua BTC spot để tích sản.
- Session OS: Khuya/sớm, Sáng VN, Chiều VN, Tối chuẩn bị Mỹ, Mỹ mở cửa.
- Slogan của Lão phù hợp kết quả.
- Hand Lock, kill switch, journal, export/import JSON.

## Nguyên tắc an toàn

- App chỉ lập phiếu thủ công, không đặt lệnh.
- Không auto trade.
- Không private API.
- Không đăng nhập.
- Không lưu API key.
- Không tracking.
- Không phải lời khuyên tài chính.
- Futures x20 là high risk. Mặc định chỉ để tính toán phiếu, không khuyến nghị tăng rủi ro.

## Nguồn rule V1.0

- Short Survival dùng thông số DZ PILOT 135: BTC/USDT-SWAP, manual only, isolated, Short only, 4H closed candle, 15M execution, Grade A, Trend Down, Fitness >= 92, ATR 0.6% - 2.2%, EMA20 distance 1.0% - 2.8%, volume ON, no chase 0.15%, limit only, TP 0.70%, SL 0.30%, expiry 12 nến 15M / 3 giờ, one trade/day, kill switch.
- Long dùng tinh thần kiểm soát rủi ro TQOS V3.3: 4H, trend/RSI/ADX/ATR/EMA/crash score, không phá entry/exit thật của bot, không gọi đây là bot tự động.
- Spot dùng logic tích sản: chia vốn, mua nhỏ, treo thang, giữ dip reserve.

## Cách chạy local

Mở trực tiếp `index.html` bằng trình duyệt, hoặc chạy server tĩnh:

```bash
python -m http.server 8080
```

Sau đó mở:

```text
http://localhost:8080
```

## Cách test

```bash
npm run check
npm run validate
```

## Cách deploy Vercel

```bash
npm run check
npm run validate
git status
git add .
git commit -m "Release V1.0.0 Lao BTC Control OS"
git push origin main
npx vercel --prod
```

## Cách deploy GitHub Pages

Đẩy toàn bộ source lên repo GitHub, bật Pages cho branch `main` hoặc folder root.

## Cách dùng app

1. Mở app.
2. Bấm **Cập nhật giá BTC**.
3. Xem banner kết luận và slogan.
4. Kiểm tra session hiện tại.
5. Xem Long/Short card.
6. Chỉ copy phiếu nếu app không khóa và điều kiện đủ tốt.
7. Với spot, copy thang mua BTC nếu muốn tích sản.
8. Sau khi có kết quả trade, ghi lại bằng journal ngoài app hoặc nâng cấp V1.1 để nhập WIN/LOSS chi tiết.

## Backup / Restore

- Bấm **Export JSON** để sao lưu settings/history/losses.
- Bấm **Import JSON** để khôi phục.
- Dữ liệu nằm trong localStorage:
  - `LAO_BTC_CONTROL_OS_settings`
  - `LAO_BTC_CONTROL_OS_history`
  - `LAO_BTC_CONTROL_OS_losses`
  - `LAO_BTC_CONTROL_OS_version`

## Giới hạn V1.0

- Win Proxy là điểm rule, không phải win rate thật.
- Chưa có backtest session thật bên trong app.
- Chưa có nhập kết quả từng trade WIN/LOSS trực tiếp trong journal.
- Dữ liệu OKX public có thể bị chặn bởi mạng, CORS, khu vực hoặc rate limit.
- Nếu không cập nhật được giá, app chỉ cho xem dữ liệu cũ và hiện STALE_DATA.

## Version

V1.0.0 — Manual BTC Futures + Spot Accumulation PWA.
"# btctrade" 
