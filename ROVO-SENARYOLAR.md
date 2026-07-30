# Rovo ile Geliştirme Süreçlerini AI ile Optimize Etme Senaryoları

Odak alanları: **(A) Geliştirme iş akışı — commit/PR ↔ Jira issue otomasyonu** ve **(B) Kod inceleme / PR özetleme (Rovo Dev)**.

## Ön koşullar

- GitHub organizasyonu **GitHub for Jira** app'i ile Jira'ya bağlı (kurulu olduğunu belirttin ✅)
- Jira'da **Smart Commits** açık (Jira Settings → Applications → DVCS accounts, veya GitHub for Jira app ayarları)
- Rovo Dev lisansı organizasyon düzeyinde aktif
- Rovo Dev **code review** özelliği hem GitHub organizasyonu hem de `checkout-service` repo düzeyinde açık

---

## A) Geliştirme İş Akışı: commit/PR ↔ Jira Issue Otomasyonu

### Senaryo A1 — Otomatik durum güncellemesi (Smart Commit)

- Branch adı: `feature/CHK-101-payment-retry`
- Geliştirme sırasında: `git commit -m "CHK-101 add retry logic for failed payments"` → Jira'da issue'nun **Development** panelinde commit otomatik görünür.
- Review'a alınırken: `git commit -m "CHK-101 #comment Retry mekanizması tamamlandı #in-review"` → issue otomatik "In Review" durumuna geçer, yorum düşer.
- Merge sonrası: `git commit -m "CHK-101 #resolve Retry mekanizması mergelendi"` → issue otomatik "Done"a taşınır.
- **Kazanım:** Kimse elle Jira'ya girip statü değiştirmez; PM/lead her an gerçek durumu görür.

### Senaryo A2 — Rovo Chat ile sprint durumu sorgulama

- Team lead, Jira/Slack/Teams içinden Rovo Chat'e sorar: *"checkout-service'te bu sprintte açık PR'lar ve bağlı issue'ların durumu nedir?"*
- Rovo, Teamwork Graph (GitHub connector) sayesinde GitHub PR verisiyle Jira issue verisini birleştirip tek özet döner: hangi PR review bekliyor, hangi issue blocked, hangi commit hangi issue'ya bağlı.
- **Kazanım:** Standup süresi kısalır; ayrı ayrı GitHub + Jira kontrolü gerekmez.

### Senaryo A3 — Otomatik release notu / Confluence sayfası

- Sprint kapanışında bir Rovo agent, epic'e bağlı tüm issue + commit/PR geçmişini toplayıp Confluence'da "Release Notes — checkout-service vX.Y" sayfasını otomatik oluşturur.
- **Kazanım:** Release notu yazımı saatlerden dakikalara iner.

### Senaryo A4 — Eksik issue referansı uyarısı

- Bir PR'daki commit mesajlarında Jira issue key yoksa veya branch adıyla issue key uyuşmuyorsa, otomasyon (Rovo/GitHub Action) PR'a yorum bırakır: *"Bu PR'da Jira issue referansı bulunamadı, commit mesajına `CHK-xxx` formatında ekleyin."*
- **Kazanım:** Development panel linkleri hiç kopmaz, iş takibi (traceability) %100 korunur.

---

## B) Kod İnceleme ve PR Özetleme (Rovo Dev Code Review)

### Senaryo B1 — Acceptance criteria kontrolü

- `CHK-101` issue'suna bağlı PR açılır.
- Rovo Dev otomatik tetiklenir (PR oluşturulunca + her yeni commit'te), Jira'daki issue'nun acceptance criteria'sını okur.
- Kod bu kriterleri karşılamıyorsa inline yorum bırakır: *"Acceptance criteria'da 'retry en fazla 3 kez denenmeli' deniyor ama kodda limit yok (satır 45)."*
- Güvenlik/performans sorunlarını da ayrıca işaretler (ör. SQL injection riski, N+1 query, eksik null-check).
- **Kazanım:** İnsan reviewer sadece mimari/iş mantığı kararlarına odaklanır; checklist kontrolünü Rovo yapar.

### Senaryo B2 — Manuel tetikleme ile hızlı ön-analiz

- Karmaşık bir PR'da geliştirici yorum olarak `@atlassian /review` yazar.
- Rovo Dev anında analiz edip sonucu PR'a yorum olarak bırakır.
- **Kazanım:** CI/CD tamamlanmadan, merge öncesi hızlı ön kontrol imkânı.

### Senaryo B3 — Takıma özel review standartları

- Repoda `.rovodev/.review-agent.md` dosyasına takım standartları yazılır (ör. "Tüm public endpoint'ler için unit test zorunlu", "Ödeme servisinde raw SQL string concatenation yasak").
- Rovo Dev sonraki tüm review'larda sadece bu kurallara göre yorum yapar; gürültü azalır.
- **Kazanım:** Review kalitesi standardize olur; yeni takım üyeleri kuralları PR yorumlarından öğrenir.

### Senaryo B4 — PR özeti ve risk analizi

- Büyük bir PR açıldığında Rovo otomatik özet bırakır: değişen dosyalar, Jira bağlamından çıkarılan amaç, riskli alanlar (ödeme, auth, migration).
- **Kazanım:** Reviewer nereye odaklanacağını saniyeler içinde anlar, kritik alanlar atlanmaz.

---

## Uygulama Yol Haritası

1. `checkout-service` reposunda GitHub for Jira app bağlantısını doğrula (zaten yapıldı ✅).
2. Jira → Settings → Applications → DVCS accounts üzerinden Smart Commits'i aç.
3. Rovo Dev'i organizasyon düzeyinde aktive et, `checkout-service` reposunda **code review**'ı aç (PR oluşturulunca + her commit'te çalışacak şekilde ayarla).
4. Takım için commit/branch/PR naming convention'ı belirle: her zaman `ISSUE-KEY` ile başla.
5. `.rovodev/.review-agent.md` ile takıma özel review kurallarını tanımla.
6. 2 haftalık pilot sonrası şu metrikleri karşılaştır: ortalama PR review süresi, Jira statü güncelleme gecikmesi, merge sonrası bulunan bug sayısı.

## Referanslar

- Jira Smart Commits: https://support.atlassian.com/jira-software-cloud/docs/process-issues-with-smart-commits/
- Rovo Dev Code Review: https://www.atlassian.com/software/rovo-dev/code-review
- Rovo Dev code review etkinleştirme: https://support.atlassian.com/rovo/docs/activate-code-reviews-in-your-repository/
- Teamwork Graph GitHub connector: https://www.atlassian.com/blog/ai-at-work/rovo-github-software-teams
