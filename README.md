# Chat Tribo

Frontend do chat e módulos de voz e conversa do FastAPI do Tribo OS. O desktop hospeda a interface na mesma origem autenticada de /api/ai e /api/voice. O seletor permite comparar Qwen e LFM2, Vox e Whisper, Piper e Kokoro. O guia e o histórico usam os serviços da conta ativa.

Os arquivos em servidor acompanham a implementação instalada no Tribo. Os modelos e os executáveis são dependências da máquina. Os serviços FreeBSD em rc.d iniciam a inferência local. O repositório contém apenas código e recursos da interface. Para desenvolver, abra o frontend a partir do desktop com as rotas FastAPI de voz e conversa ativas.
