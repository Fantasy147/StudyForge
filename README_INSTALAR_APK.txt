STUDYFORGE MOBILE — PROJECTO ANDROID (RELEASE ASSINADA)

Este projecto empacota o StudyForge V10 numa aplicação Android. A interface móvel e os recursos CSS/JS ficam dentro de WebView. O APK debug original era assinado com uma chave de debug temporária; este projeto atualizado permite gerar uma versão RELEASE assinada com uma chave própria e persistente.

IMPORTANTE SOBRE O PLAY PROTECT
A assinatura release é necessária para manter a identidade da app entre versões e permitir atualizações sem reinstalar. Não garante que o Google Play Protect deixe de apresentar avisos: apps instaladas fora da Play Store podem continuar a ser sinalizadas como desconhecidas.

PREPARAR A CHAVE DE ASSINATURA (Windows)
1. No PC, abre o Terminal/PowerShell numa pasta segura (não dentro do projeto nem do GitHub).
2. Executa (substitui os valores e escolhe uma password forte):
   keytool -genkeypair -v -keystore studyforge-release.jks -alias studyforge -keyalg RSA -keysize 2048 -validity 10000
3. Guarda a keystore e as passwords num local seguro. Nunca as coloques no repositório, nem as partilhes.
4. Para converter o ficheiro em Base64, no PowerShell executa:
   [Convert]::ToBase64String([IO.File]::ReadAllBytes("studyforge-release.jks"))
5. Copia a saída Base64. No GitHub, abre o repositório > Settings > Secrets and variables > Actions > New repository secret e cria estes 4 secrets:
   SIGNING_KEY_BASE64 = saída Base64 do ficheiro JKS
   SIGNING_STORE_PASSWORD = password do keystore
   SIGNING_KEY_ALIAS = studyforge
   SIGNING_KEY_PASSWORD = password da chave (a password pedida no keytool; se for igual, repete)

COMPILAR
1. Substitui os ficheiros do repositório pelos desta versão, preservando a estrutura .github/workflows.
2. GitHub > Actions > Build StudyForge APK > Run workflow.
3. Quando terminar com sucesso, descarrega o artifact StudyForge-release-apk.
4. Extrai o ZIP e instala app-release.apk no telefone.

ATUALIZAÇÕES
Preserva SEMPRE o ficheiro studyforge-release.jks e as passwords. Para compilar versões futuras, reutiliza os mesmos secrets e aumenta versionCode. Perder a keystore pode impedir atualizações assinadas da app instalada.

CONTEÚDO
- StudyForge V10 mobile: importação TXT/MD/PDF/DOCX, gerador offline, flashcards, histórico, estatísticas e revisão inteligente.
- IA configurável por endpoint compatível com OpenAI Chat Completions (Internet, modelo e chave API); não inclui chave e o fornecedor pode cobrar.
- Seleção de documentos através do picker Android.
- Android minSdk 24.
