# Teacher — an AI skill that teaches instead of just answering

[Türkçe](#türkçe) below.

`learning-tutor` is an [Agent Skill](https://agentskills.io) (open `SKILL.md` format) that works in **Claude Code, Claude.ai, Gemini CLI** and other tools that support Agent Skills. It turns your AI assistant into an evidence-based tutor for any subject:

- **Mixed teaching style**: a short explanation with a visual and a worked example, then guided questions with a 6-level hint ladder.
- **No answer-dumping**: one step per turn, and the learner always tries first.
- **Four ways to check understanding**: practice problems (easy → exam-style, interleaved), quizzes/flashcards, "explain it back" (Feynman), and error-hunting.
- **Memory across sessions**: a progress notebook with mastery levels, a misconception log, and an **exam-aware Leitner spaced-repetition** schedule.
- **Grounded in your material**: it uses your lecture notes, PDFs and past exams, and flags anything outside their scope.
- **Exam planning**: it plans backward from the exam date, mixes topics in the final weeks, and runs mock exams.

The design follows learning-science research: Dunlosky et al. 2013 (practice testing and spacing), Cepeda et al. 2008 (optimal spacing), VanLehn 2011 (step-level feedback), Kestin et al. 2025 (an AI tutor that more than doubled learning gains), and Bastani et al. 2025 (unguarded AI that lowered exam scores).

## Install

**Claude Code**
```bash
# personal (all projects)
cp -r learning-tutor ~/.claude/skills/
# or per project
cp -r learning-tutor .claude/skills/
```
In Claude Code the progress notebook is saved as `learning/progress.md` in your project folder, so keep your course notes in the same folder.

**Claude.ai / Claude app**: zip the `learning-tutor` folder and upload it from the settings page where you manage skills. Without file access, the tutor uses memory if it's on. Otherwise it gives you the updated notebook at the end of each session to paste back next time.

**Gemini CLI**
```bash
# personal (all projects)
cp -r learning-tutor ~/.gemini/skills/
# or per project
cp -r learning-tutor .gemini/skills/
```
Run `/skills list` inside Gemini CLI to check that it was found. If your version doesn't have skills turned on yet, enable Agent Skills in `/settings`. Gemini asks for permission the first time it activates the skill.

**Gemini app (gemini.google.com)**: the web app doesn't load skill folders. Create a **Gem**, paste the contents of `SKILL.md` (without the `---` header) into its instructions, and upload the three files in `references/` as its knowledge.

## Use
Just ask to learn something:
> "I have a Calculus 3 midterm on April 12, here are my lecture notes. Teach me partial derivatives."
> "Quiz me on what we did last time."

## Structure
```
learning-tutor/
├── SKILL.md                      # rules, hint ladder, session flow
└── references/
    ├── progress-notebook.md      # notebook template, mastery scale, Leitner schedule
    ├── stem.md                   # problem-solving schema, misconceptions
    └── exam-prep.md              # exam planning
```

## License
MIT — see [LICENSE](LICENSE).

---

## Türkçe

`learning-tutor`; Claude Code, Claude.ai ve Gemini CLI'da aynı şekilde çalışan bir Agent Skill. Yapay zekâ asistanını sadece cevap veren değil, gerçekten **öğreten** bir öğretmene dönüştüren bir skill:

- Önce kısa bir anlatım yapar (bir görsel ve bir çözümlü örnekle), sonra kademeli ipuçlarıyla seni sorularla yönlendirir.
- Çözümü hazır vermez: her mesajda tek adım ilerler ve önce senin denemeni ister.
- Anlayıp anlamadığını dört yolla kontrol eder:
  - kolaydan sınav tipine giden, karışık pratik sorular
  - quiz ve flashcard
  - "bana geri anlat" (Feynman tekniği)
  - hata avı
- İlerlemeni bir **ilerleme defterinde** tutar: ustalık seviyeleri, kavram yanılgıları ve sınav tarihine göre ayarlanan **aralıklı tekrar** takvimi.
- Senin ders notlarına ve PDF'lerine sadık kalır, sınav tarihinden geriye doğru plan çıkarır.

**Kurulum:** `learning-tutor` klasörünü Claude Code için `~/.claude/skills/`, Gemini CLI için `~/.gemini/skills/` içine kopyala. Gemini web uygulamasında bir **Gem** oluştur: `SKILL.md`'nin içeriğini talimatlara yapıştır, `references/` dosyalarını da bilgi olarak yükle. Sonra "Yarın Modern Fizik vizem var, notlarım burada, fotoelektrik olayı öğret" gibi bir şey yazman yeterli.
