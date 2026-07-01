# 自動化殭屍掃描靶機與 SSH 服務偵測

本專題實作了 TCP 隱蔽式掃描中的經典技術 —— **殭屍掃描（Idle Scan）**，用於隱蔽驗證目標主機（Target）的 SSH 服務（Port 22）存活狀態。透過自製的 Python 自動化腳本，克服了傳統手動下指令因時間差（Time Gap）導致背景流量污染 IPID 的實務缺陷，將偵測間隔縮短至微秒級，大幅提升偵測準確率，並達成高度隱蔽的網路偵察。

## 技術原理與反向推理機制

運用 TCP/IP 協議之行為特性，進行 SSH 服務之狀態的邏輯反向推理：

1. **初始基準建立**：Detector 向 Zombie 主機發送非預期的 `SYN/ACK`，誘導其核心回應 `RST` 封包，藉此獲取初始 IPID 基準線。
2. **身分偽造欺騙**：Detector假冒 Zombie 主機之source IP，發送 `SYN` 封包刺探 Target 主機 Port 22。
3. **行為狀態判定**：
   * **情境一（服務開啟）**：目標回應 `SYN/ACK` 給殭屍主機，迫使 Zombie 主機回應 `RST`（IPID 遞增），最終探測**增量為 2**。
   * **情境二（服務關閉）**：目標直接回應 `RST` 給殭屍主機，依規範 Zombie 主機對 `RST` **保持沉默並直接丟棄**（IPID 未消耗），最終探測**增量為 1**。

---

##  網路拓樸與三方交握流程

本實驗採用全虛擬化環境搭建三方網路拓樸，包含以下三台虛擬機：
1. **Kali Linux (Detector)**：執行自製 Scapy Python 偵測腳本。
2. **Windows XP (Zombie)**：中間人殭屍主機，IP 為 `192.168.132.143`。
3. **Metasploitable (Target)**：目標靶機（SS），IP 為 `192.168.132.133`。

執行殭屍掃描時，透過觀測中間 Zombie 的 IPID 增量變化，即可推論出 Target 的 SSH 服務是否開啟。

### 網路拓樸與 TCP/IP 三方交握之封包架構圖
![網路拓樸與封包流程](殭屍掃描ssh服務_網路拓樸.png)

---

## 雙情境實驗驗證與對照

分別透過兩個模擬 SSH 服務「開啟」與「未開啟」的情境，來驗證 Python 自動化殭屍掃描腳本的準確性：

### 情境一：Target SSH 服務有開啟

在目標靶機（SS）上確認 SSH 服務處於啟動狀態：
![Target SSH 開啟狀態](ss(target)_ssh_service_enable_status.png)

執行 Python 自動化殭屍掃描腳本，成功偵測到 **增量為 2**，精準判定連接埠為 **OPEN (開啟)**：
![偵測結果為開啟](殭屍掃描_掃描後偵測ssh服務有開啟.png)

---

### 情境二：Target SSH 服務沒有開啟

在目標靶機（SS）上關閉 SSH 服務並確認狀態：
![Target SSH 關閉狀態](ss(target)_ssh_service_disable_status.png)

再次執行 Python 自動化殭屍掃描腳本，成功偵測到 **增量為 1**，精準判定連接埠為 **CLOSE (關閉)**：
![偵測結果為關閉](殭屍掃描_掃描後偵測ssh服務沒有開啟.png)

---

##  如何運行本專案

請確保在 Kali Linux 中已安裝 `scapy` 程式庫，並以 `root` 權限執行腳本：

```bash
sudo python3 zombie_scan.py
