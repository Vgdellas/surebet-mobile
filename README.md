# Surebet Mobile (Termux) — Pacote Pronto

Este pacote contém uma **versão simples** de um app de surebet que roda localmente no seu celular Android usando **Termux**.
Ele NÃO faz scraping automático — em vez disso você envia (upload) um arquivo CSV com odds e o app encontra arbitragens (surebets) entre as casas presentes no arquivo.

## Conteúdo
- `app.py` — aplicação Flask (web) que lê CSV e encontra surebets.
- `odds_sample.csv` — exemplo de arquivo CSV.
- `requirements.txt` — dependências Python (apenas Flask).

## Formato do CSV
Cada linha:  
```
book,event,market,outcome,odd
```
Exemplo:
```
BetA,Flamengo x Palmeiras,1x2,Flamengo,2.10
BetB,Flamengo x Palmeiras,1x2,Empate,3.30
BetC,Flamengo x Palmeiras,1x2,Palmeiras,3.60
```

## Instalação (Termux, Android)
1. Instale Termux (F-Droid ou APK atualizado).
2. Abra Termux e rode:
   ```
   pkg update -y
   pkg upgrade -y
   pkg install python git -y
   pip install -r requirements.txt
   ```
   (Você pode copiar o `requirements.txt` para o celular e usar `pip install -r requirements.txt`.)

3. Coloque `app.py` e `odds_sample.csv` no diretório (use `termux-setup-storage` ou transfira por USB).

4. Rode:
   ```
   python app.py
   ```
5. Abra o navegador do celular e acesse:
   ```
   http://127.0.0.1:5000/
   ```

6. Clique em "Enviar CSV" e faça upload do `odds_sample.csv` (ou o seu próprio CSV). O app mostrará as odds carregadas e as surebets encontradas (se houver).

## Dicas
- Para manter o app rodando em background: use `termux-wake-lock` e rode com `nohup python app.py &` (ou use um terminal separado).
- O app é local e simples: ideal para testar lógica de arbitragem. Para automatizar scraping, é preciso criar adaptadores para cada casa (posso ajudar depois).

## Avisos
- Casas de aposta podem limitar ou encerrar contas que façam arbitragem.
- Scraping pode violar termos de uso de alguns sites.
- Sempre confira odds antes de apostar (mudam rápido).
- Use com responsabilidade.

## Precisa de ajuda?
Se quiser, eu posso:
- Gerar scrapers para casas específicas (Betano, Bet365, etc).
- Melhorar a interface (exportar stakes CSV, alertas).
- Transformar em APK ou hospedar num serviço gratuito.

Bons testes!
