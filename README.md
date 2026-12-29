# VÉU — Operações de Campo

MVP original de infiltração mobile-first, executado diretamente no navegador. Visual 2D top-down com personagens modulares em blocos, mapa compacto reutilizado e layout alterado por contrato. Não usa marcas, personagens, mapas ou assets de terceiros.

## Como jogar

Abra `index.html` em um navegador moderno ou inicie um servidor estático na raiz do projeto, por exemplo:

```bash
python3 -m http.server 8000
```

Acesse `http://localhost:8000`. O progresso é salvo localmente no navegador (`localStorage`, chave `veu-save`).

### Controles

- **Desktop:** WASD/setas para mover, Shift para correr, C para agachar, E ou Espaço para interagir, F para ação/neutralização, Q para alternar disfarce (perto de um armário), Esc para pausar. Arraste o mouse na área de jogo para orientar o personagem.
- **Celular/tablet:** joystick à esquerda; botões à direita para agachar, correr (segure), interagir e ação. A barra de objetivo e suspeita fica no topo.
- Aproxime-se do alvo e use **Ação** ou **Interagir**. Neutralize o alvo principal, então siga até a extração ao sul e interaja ou toque em **Extrair**.
- Armários alternam entre aparência civil e equipe. Agachar reduz a detecção. Linhas de visão são interrompidas por paredes.

## Conteúdo

- Base segura com três contratos originais, economia, prestígio e desbloqueio sequencial.
- Três células rivais: Maré Baixa, Círculo de Cobre e Jardim Cinza.
- Guardas e alvo com patrulha simples, campo de visão, suspeita, alerta e perseguição.
- Disfarce, interação com terminal/armário, neutralização e extração.
- Um blockout modular pequeno com paredes, divisórias, cobertura, adereços e variações por missão.
- Recompensas em créditos e XP; contratos concluídos permanecem salvos no mesmo dispositivo/navegador.

## Limitações conhecidas do MVP

- É um protótipo 2D top-down (não uma câmera 3D em terceira pessoa); os personagens são desenhados por código e o cenário não usa assets externos.
- Combate, inventário de armas, som, tutorial, upgrades funcionais e comportamento avançado de NPC foram cortados para manter o build leve e jogável sem dependências.
- O disfarce reduz a distância de detecção, mas não altera a reação individual dos NPCs; correr não possui ruído simulado. Perder duas vezes a ocultação encerra a operação.
- O botão de extração funciona quando o jogador está no ponto de saída; caso contrário, mostra uma indicação de rota.
- Requer conexão apenas para carregar as fontes tipográficas hospedadas; fontes locais do sistema são usadas como fallback.

## Critérios rápidos de teste

1. Inicie o jogo e abra a base.
2. Comece o contrato 01, mova-se com WASD/joystick e observe patrulhas e suspeita.
3. Aproxime-se do alvo destacado e use F / Ação.
4. Vá para a saída no limite sul e extraia. A recompensa e o XP devem atualizar na base.
5. Recarregue a página: o contrato concluído e o saldo devem persistir; os próximos contratos desbloqueiam em sequência.
