# Hanuman 24x7 YouTube Live — Free GitHub Actions Setup (No Card)

Ye setup **₹0**, **no credit/debit card**, aur **AntiGem/phone 100% band** rakh kar din ke 4 slots mein (`05:30 AM`, `11:30 AM`, `05:30 PM`, `11:30 PM` IST) lagatar YouTube Live chalata hai.

## Step 1: Naya GitHub Repo Banao (Public recommended for unlimited free minutes)
- Secondary/separate GitHub account use karna safest hai.
- Repo name example: `hanuman-bhajan-live`
- **Public** repo pe GitHub Actions minutes **unlimited free** hote hain. (Private pe 2,000 min/month limit hoti hai.)
- `YT_STREAM_KEY` hamesha **Secrets** mein rahega — public repo mein bhi koi dekh nahi sakta.

## Step 2: Workflow File Upload Karo
Is exact path pe upload karo:
`.github/workflows/hanuman_live.yml`

## Step 3: 1.37 GB Master Video Release Mein Upload Karo
GitHub normal repo mein max 100 MB allow karta hai, par **Releases** mein **2 GB per file** allowed hai:
1. Repo → **Releases** → **Create a new release**
2. Tag name: `live-v1`
3. Upload file: `/sdcard/DCIM/Camera/Hanuman_24x7_Live_Master_1080p.mp4` (`1.37 GB`)
4. **Publish release**

## Step 4: YouTube Stream Key Secret Add Karo
1. Repo → **Settings** → **Secrets and variables** → **Actions**
2. **New repository secret**:
   - Name: `YT_STREAM_KEY`
   - Secret: Apni YouTube Studio Live Stream Key

## Step 5: Test & Auto-Live Start Karo
- **Actions** tab → **Hanuman 24x7 YouTube Live** → **Run workflow**
- Pehli baar test ke liye `duration_minutes` = `5` daal ke check kar lo ki YouTube Live chal raha hai.
- Uske baad **cron schedule** apne aap roz 4 baar (`5h 45m` each) chalega — AntiGem aur phone band rakh sakte ho!
