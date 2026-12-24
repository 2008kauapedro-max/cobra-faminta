# Cobra Faminta — áudios dos presentes

O jogo (cobra-faminta.vercel.app) toca os áudios desta pasta `audios/` quando chega presente.

**Como funciona o nome do arquivo:** a primeira palavra (antes do primeiro `_`) diz o presente.
O resto do nome é livre, serve só pra você saber qual é qual.

| Começo do nome | Quando toca |
|---|---|
| `perfume_` | Perfume (40 maçãs) |
| `rosa1_` | Rosa de 1 moeda |
| `rosa20_` | Rosa de 20 moedas |
| `capivara_` | Capivara (turbo) |
| `buque_` | Buquê (15 maçãs) |
| `rosquinha_` | Rosquinha (30 bombas) |
| `bola_` | Bola de futebol (dinamite) |
| `bone_` | Boné (10 maçãs) |
| `tiktok_` | Presente TikTok (1 bomba) |
| `outros_` | Qualquer outro presente |
| `seguiu_` | Alguém seguiu |
| `vitoria_` | Arena cheia (vitória) |
| `dourada_` | Cobra comeu a maçã dourada |
| `bomba_` | Bomba explodindo na cobra |

Se tiver mais de um arquivo com o mesmo começo (ex.: `tiktok_1_...`, `tiktok_2_...`), o jogo sorteia um, sem repetir o mesmo seguido.

**Pra trocar ou adicionar:** Add file → Upload files, dentro da pasta `audios`. Pode levar algumas horas pro jogo pegar a mudança (cache do jsDelivr).
Use mp3 curto (1 a 4 segundos).
