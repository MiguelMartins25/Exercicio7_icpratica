# Introdução à Computação - Aula 7 (P)
### Git: Branches, Rebase e LFS

**Objetivo:**  
Aplicar os conhecimentos de Git aprendidos até agora, explorando o uso de **branches**, **rebase** e **Git LFS** num repositório individual.

---

## Fazer Clone do Repositório

Clona o repositório base para o teu computador:

```bash
git clone https://github.com/rafaeldavidjose/IC_aula_7_P_exercicios.git
cd IC_aula_7_P_exercicios
```

Verifica que o projeto contém:

```
assets/
    large_image.png
README.md
README_modelo.md
```

---

## Exercício 1 - Git LFS

Ativa o **Git LFS** e garante que o ficheiro grande é tratado corretamente.

- Instala e configura o LFS.  
- Adiciona as alterações necessárias ao repositório.  
- Faz commit e push das alterações para o teu repositório remoto.  
- Confirma no GitHub se o ficheiro grande aparece como **“Stored with Git LFS”**.  

> **Dica:** consulta os comandos vistos na aula 6 (`git add`, `git commit`, `git push`) e na aula 7 (`git lfs install`, `git lfs track`).

---

## Exercício 2 - Branches

Cria uma nova **branch** para desenvolver em paralelo à *main*.

- Cria uma branch com um nome apropriado (ex.: `feat_[numero]`).  
- Faz alterações ao ficheiro `README_modelo.md` (adiciona informação tua).  
- Regista as alterações com commit.  
- Envia a branch para o remoto e cria um *Pull Request* para a *main*.  
- Depois de testado, faz *merge* da branch para a *main*.  

> **Lembra-te:** evita fazer *push* direto à *main*.

---

## Exercício 3 - Rebase

Pratica a utilização do **rebase** para manter um histórico linear.

- Atualiza o conteúdo da *main* para garantir que está sincronizada.  
- Cria uma nova branch (ex.: `fix_[numero]`) e faz algumas alterações.  
- Executa o rebase dessa branch sobre a *main*.  
- Se surgirem conflitos, resolve-os e continua o processo.  
- Faz o *push* da branch rebaseada e verifica o histórico de commits.  

> **Comandos úteis:** `git pull`, `git rebase`, `git add`, `git log`, `git push`.

---

## Exercício 4 - Histórico e Commits

Explora os comandos para visualizar e gerir o histórico.

1. Cria um novo ficheiro de texto e faz commit.  
2. Verifica o histórico resumido dos teus commits.  
3. Faz uma pequena alteração num ficheiro existente e analisa a diferença antes do commit.  
4. Reverte uma alteração para a versão anterior.  

> **Comandos possíveis:** `git log`, `git diff`, `git restore`.

---

## Exercício 5 - Estado do Repositório

Observa os estados possíveis dos ficheiros.

- Cria um novo ficheiro e confirma o estado inicial.  
- Adiciona-o ao staging area e verifica novamente o estado.  
- Faz commit e verifica o estado final.  
- Remove um ficheiro do repositório e confirma a alteração.

> **Comandos úteis:** `git status`, `git add`, `git commit`, `git rm`.

---

## Exercício 6 - Repositório Remoto

Simula a criação e sincronização entre repositório local e remoto.

- Cria um novo repositório no GitHub.  
- Liga o repositório local ao remoto.  
- Envia os commits locais para o GitHub.  
- Faz uma pequena alteração no GitHub e sincroniza novamente para o teu computador.

> **Comandos úteis:** `git remote add origin`, `git push origin main`, `git pull origin main`.

---

## Exercício 7 - Revisão Geral

Combina todos os conceitos:

1. Cria uma nova branch.  
2. Adiciona uma imagem nova à pasta `assets/`.  
3. Configura-a para ser rastreada com LFS.  
4. Faz commit e push.  
5. Rebaseia essa branch sobre a *main* e faz merge final.  

---

### 💡 Sugestões

- Garante que fazes **commits pequenos e descritivos**.  
- Verifica frequentemente o estado do repositório (`git status`).  
- Usa `git log --oneline --graph` para visualizar o histórico.  
- Mantém o repositório atualizado com `git pull`.

---