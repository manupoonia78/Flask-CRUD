<!-- README crafted with an animated SVG kit: pure SVG + CSS, no JavaScript, so it renders on GitHub. -->
<div align="center">

<a href="https://manupoonia78.github.io/#Flask-CRUD"><img src=".github/assets/banner.svg" width="100%" alt="Flask × S3: Upload, list and download files from S3, tested with moto."></a>

<br>

  <a href="#-quick-start"><img src=".github/assets/btn-start.svg" height="48" alt="Run it"></a>
  <a href="#-api"><img src=".github/assets/btn-api.svg" height="48" alt="Endpoints"></a>

<br><br>

<img src="https://img.shields.io/github/languages/top/manupoonia78/Flask-CRUD?style=flat-square&color=F59E0B&labelColor=0B1118" alt="Top language">
<img src="https://img.shields.io/github/last-commit/manupoonia78/Flask-CRUD?style=flat-square&color=F59E0B&labelColor=0B1118" alt="Last commit">
<img src="https://img.shields.io/github/stars/manupoonia78/Flask-CRUD?style=flat-square&color=F59E0B&labelColor=0B1118" alt="Stars">
<img src="https://img.shields.io/github/license/manupoonia78/Flask-CRUD?style=flat-square&color=F59E0B&labelColor=0B1118" alt="License">

</div>

<h3 align="center">A Flask API with JWT-protected user CRUD and an S3 file drive, plus tests that never touch real AWS.</h3>

## 🔌 API

**Auth:** `GET /login` with HTTP Basic credentials returns a JWT valid for 30 minutes. Send it as the `x-access-token` header on every other route.

| Route | Method | Does |
|---|---|---|
| `/login` | GET | Basic-auth login → `{ "token": "…" }` |
| `/user` | GET · POST | List users · create a user (hashed password) |
| `/user/<public_id>` | GET · PUT · DELETE | Fetch · promote to admin · delete |
| `/storage` | GET | Lists the files in the S3 bucket, with an upload form |
| `/upload` | POST | Uploads a file to S3 via `upload_file()` |
| `/download/<filename>` | GET | Streams a file back from S3 via `download_file()` |

## 🧭 How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0B1118','primaryTextColor':'#F0F6FC','primaryBorderColor':'#F59E0B','secondaryColor':'#111A24','tertiaryColor':'#0B1118','lineColor':'#22D3EE','textColor':'#8B949E','fontFamily':'ui-monospace,SFMono-Regular,Menlo,monospace','fontSize':'14px','clusterBkg':'#0B111800','clusterBorder':'#F59E0B','edgeLabelBackground':'#0B1118'}}}%%
flowchart LR
  B["🌐 Client"] -- "Basic auth" --> L["/login"]
  L -- "JWT" --> B
  B -- "x-access-token" --> F["Flask routes<br/>@token_required"]
  F --> DB[("SQLite<br/>SQLAlchemy users")]
  F --> S["s3.py<br/>boto3 helpers"] --> AWS[("Amazon S3")]
  T["🧪 pytest"] --> S
  T -. "moto mocks S3" .-> M[("in-memory S3")]
```

## 🚀 Quick start

```bash
git clone https://github.com/manupoonia78/Flask-CRUD.git && cd Flask-CRUD
pip install -r requirements.txt
pytest test_s3.py             # runs against moto's mock S3, no AWS needed
python api.py                 # needs AWS credentials for the S3 routes
```

> [!TIP]
> Before running it anywhere real, set your own `SECRET_KEY` and point `SQLALCHEMY_DATABASE_URI` at a local path in `api.py`.

Or in Docker: `docker build -t flask-crud . && docker run -p 5000:5000 flask-crud`

**Stack:** Flask · Flask-SQLAlchemy · PyJWT · boto3 · moto · pytest · Docker. **License:** [MIT](LICENSE).

---

<div align="center">

<a href="https://manupoonia78.github.io/"><img src=".github/assets/btn-portfolio.svg" height="48" alt="Interactive portfolio"></a>
<a href="https://github.com/manupoonia78"><img src=".github/assets/btn-more.svg" height="48" alt="More projects"></a>

<sub>Made by <a href="https://github.com/manupoonia78">Manu</a>. Explore every project in the <a href="https://manupoonia78.github.io/">interactive portfolio</a>.</sub>

</div>
