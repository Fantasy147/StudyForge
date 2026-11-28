# StudyForge

STUDYFORGE MOBILE — PROJECTO ANDROID

Esta pasta contém um projecto Android Studio que empacota o StudyForge V10 dentro de uma app Android. A interface e os ficheiros CSS/JS foram mantidos e adaptados para ecrãs móveis (navegação inferior e controlos maiores). O conteúdo é servido dentro de WebView através de WebViewAssetLoader (origem HTTPS local), para melhor compatibilidade com APIs e segurança do WebView.

IMPORTANTE: este ZIP é o projecto Android, não um APK compilado. Não foi possível compilar o APK neste ambiente porque não há Android SDK/Gradle instalados.

COMPILAR O APK (computador com Android Studio):
1. Instala/abre Android Studio.
2. File > Open e escolhe a pasta StudyForge_AndroidProject.
3. Espera o Gradle Sync. Se solicitado, instala Android SDK Platform 35 e Build Tools.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. O APK debug estará em app/build/outputs/apk/debug/app-debug.apk. Copia para o Android e instala.

INCLUÍDO
- StudyForge V10 com biblioteca, importação TXT/MD/PDF/DOCX, gerador tradicional offline, flashcards, histórico, estatísticas e revisão inteligente.
- Layout responsivo para telefone.
- Armazenamento local WebView.
- IA configurável por endpoint compatível com OpenAI Chat Completions (Internet, modelo, chave API); não inclui chave e o fornecedor pode cobrar.
- Seleção de documentos usando o picker Android.
