# GitHub

**Repository**

Ein Repository ist eine Bibliothek von Quellcode Dokumenten (nicht zwangsläufig Quellcode).
Man muss unterscheiden zwischen einem lokalen Repository und einem Remote-Repository.
Mehr dazu im Abschnitt 'Git'.

**Master**

Erstellt man ein neues Repository ist dieses die 'Master'-Version.

**Branch (Zweig)**

Wenn man beispielsweise ein neues Feature für ein Projekt (zB eine App) schreiben will, 
erstellt man einen neuen 'Branch' von 'Master'. In diesem Branch schreibt
man dann seinen neuen Code, der das Feature bilden wird. Wenn das Feature fertig gestellt, getestet und bereit für
die Implementierung in das Projekt ist, wird der Branch mit Master verschmolzen (merge).

**Merge**

Merge bedeutet soviel wie verschmelzen, fusionieren oder vereinigen.

![alt text](https://guides.github.com/activities/hello-world/branching.png "Git & GitHub Workflow")
Source: <https://guides.github.com/activities/hello-world/>

Beispiel eines Workflow's:

1. Erstelle 'Feature' branch von 'Master'
2. Commit Changes
3. Merge 'Feature' branch in 'Master' hinein

**Pull Request (Import Anfrage)**

Wenn man sich beispielsweise an einem OpenSource-Projekt beteiligt für das man ein neues Feature schreibt,
muss man vor dem 'Merge' eine 'Pull Request' an den Besitzer des Repository's stellen. Der Besitzer des Repository's
wird dann benachrichtigt über deine Anfrage und kann sich den angebotenen Code anschauen und ihn mit dir besprechen.
Ist der Besitzer zufrieden und gibt sein OK, wird dein 'Branch' in 'Master' gemerged.

