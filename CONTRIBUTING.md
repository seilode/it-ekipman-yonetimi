# Katkı Rehberi

Her üye kendi dosyalarını **kendi GitHub hesabından** ekler. Hocanın şartı: üye başına en az 10 commit, en az 5 Pull Request, her PR'ı en az 1 kişi inceler.

## Adımlar (tarayıcıdan, kurulum gerekmez)

1. Repo sayfasında dal menüsünden `develop`'u seçin, `feature/EPIC-<no>-<ad>` adında yeni dal yazıp **Create branch** deyin.
2. Doğru klasöre girin (örn. `docs/user-stories`) → **Add file → Upload files** → dosyanızı sürükleyin.
3. Commit mesajı: `SCRUM-36 US-05: user story dosyası eklendi` → **Commit changes**. Her dosyayı ayrı commit'le yükleyin.
4. Dosyalarınızdaki `[ ... ]` yerlerini Jira'dan doldurmak için kalemle düzenleyip ayrı commit atın.
5. Bitince **Pull requests → New pull request**: base `develop`, compare sizin dalınız. Açıklamaya `Closes #<issue no>` yazabilirsiniz.
6. Review edecek kişiyi **Reviewers** kısmından seçin. Review eden en az bir somut yorum yazıp **Approve** etsin, sonra **Merge**.

## Kim kimi inceler

| PR | Açan | Review eden |
| --- | --- | --- |
| feature/EPIC-1-kimlik-guvenlik | Esma | Sude |
| feature/EPIC-2-envanter | Selin | Ece |
| feature/EPIC-3-talep-zimmet | Bahar | Sena |
| feature/EPIC-4-raporlama | Sude | Esma |
| feature/EPIC-5-rezervasyon | Ece | Bahar |
| feature/EPIC-6-bakim-tedarik | Sena | Selin |
| hotfix/BUG-03-idor → main | Sude | Esma |
| develop → main (v1.0) | Ece | Sena |
