<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Plano de Inspeção e Manutenção - Ensacadeira de Big Bag</title>
    <style>
        /* --- ESTILOS GERAIS DO FORMULÁRIO --- */
        body { font-family: 'Inter', sans-serif; margin: 0; padding: 20px; background-color: #f4f7f6; color: #333; }
        .container { 
            max-width: 1200px; 
            margin: 0 auto; 
            background: white; 
            padding: 20px; 
            border-radius: 12px; 
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
            overflow-x: auto;
        }
        h1 { color: #1abc9c; border-bottom: 3px solid #1abc9c; padding-bottom: 10px; margin-bottom: 20px; font-size: 2em; text-align: center; }
        h2 { color: #34495e; font-size: 1.5em; margin-top: 5px; }

        /* Cabeçalho da OS e WhatsApp */
        .info-header { display: flex; flex-direction: column; gap: 15px; margin-bottom: 20px; padding: 15px; border: 1px solid #bdc3c7; border-radius: 8px; background-color: #ecf0f1; }
        .header-inputs { display: flex; gap: 20px; flex-wrap: wrap; }
        .os-input { display: flex; align-items: center; gap: 10px; }
        .os-input label { font-weight: bold; color: #2c3e50; white-space: nowrap; }
        .os-input input[type="text"], .os-input input[type="tel"] { padding: 8px; border: 1px solid #bdc3c7; border-radius: 4px; font-size: 1em; width: 150px; }
        
        /* Estilos da Tabela (Formulário) */
        table { width: 100%; border-collapse: separate; border-spacing: 0; margin-top: 15px; min-width: 800px; }
        th, td { padding: 12px 15px; text-align: left; border-bottom: 1px solid #e1e8ed; border-right: 1px solid #e1e8ed; }
        th { background-color: #3498db; color: white; font-weight: 600; text-align: center; position: sticky; top: 0; z-index: 10; }
        th:first-child { border-top-left-radius: 8px; }
        th:last-child { border-top-right-radius: 8px; border-right: none; }
        td:nth-child(1), td:nth-child(3), td:nth-child(4), td:nth-child(5) { text-align: center; white-space: nowrap; }
        .radio-group label { margin: 0 5px; }
        .observation-textarea { width: 100%; min-height: 40px; border: 1px solid #ccc; border-radius: 4px; padding: 5px; resize: vertical; box-sizing: border-box; }
        .header-group { background-color: #ecf0f1; font-weight: 700; color: #2c3e50; }
        .header-group td { text-align: left; padding-left: 10px; border-top: 3px solid #bdc3c7; }
        .alerta-eletrico { color: #e74c3c; font-weight: 900; }
        .atividade-descricao { min-width: 300px; font-size: 0.95em; }

        /* Botão Principal */
        .footer-actions { text-align: center; margin-top: 30px; }
        #final-report-btn {
            background-color: #25d366; /* Verde WhatsApp */
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 8px;
            font-size: 1.1em;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 4px 8px rgba(37, 211, 102, 0.4);
            transition: background-color 0.3s, transform 0.1s;
        }
        #final-report-btn:hover { background-color: #128c7e; transform: translateY(-2px); }

        /* --- ESTILOS DO RELATÓRIO PDF (PREVIEW) --- */
        #report-preview-container {
            margin-top: 40px;
            padding: 30px;
            border: 2px solid #3498db;
            border-radius: 10px;
            background-color: #ffffff;
            display: none; /* Inicialmente oculto */
        }
        .report-header { text-align: center; margin-bottom: 20px; }
        .report-header h3 { color: #3498db; margin: 0; font-size: 1.8em; }
        .report-header p { color: #7f8c8d; margin-top: 5px; }
        
        .report-meta, .report-summary-box {
            display: flex;
            justify-content: space-between;
            background-color: #ecf0f1;
            padding: 15px;
            border-radius: 5px;
            margin-bottom: 20px;
            font-size: 1.1em;
        }
        .report-meta strong { color: #2c3e50; }

        .report-full-details h4 { 
            color: #34495e; 
            border-bottom: 2px solid #34495e; 
            padding-bottom: 5px; 
            margin-top: 25px; 
        }
        
        /* --- ESTILOS DE IMPRESSÃO (O CORAÇÃO DO PDF) --- */
        @media print {
            body { background: white; padding: 0; }
            .container { 
                box-shadow: none; 
                border-radius: 0; 
                padding: 0; 
                max-width: 100%;
                overflow: visible;
            }
            /* Oculta o formulário e botões, mostrando apenas o relatório */
            .form-content, .footer-actions, .info-header { display: none !important; }
            
            /* Garante que o relatório seja exibido em página inteira */
            #report-preview-container {
                display: block !important;
                margin: 0;
                padding: 0;
                border: none;
                box-shadow: none;
                width: 100%;
            }

            /* Estilos específicos para impressão (preto e branco) */
            h3, h4 { color: #000 !important; }
            .report-meta, .report-summary-box { background-color: #ddd !important; -webkit-print-color-adjust: exact; color-adjust: exact; }
            .report-summary-box { border-left: none !important; }
            .report-full-details h4 { border-bottom-color: #000; }
            
            /* Estilos da tabela completa no PDF */
            .full-inspection-table th { background-color: #ccc !important; color: #000 !important; -webkit-print-color-adjust: exact; color-adjust: exact; }
            .full-inspection-table td { background-color: white !important; }
            .full-inspection-table tr[style*="background-color: #ecf0f1;"] { background-color: #ddd !important; -webkit-print-color-adjust: exact; color-adjust: exact; }

            /* Forçar cores de texto para Status (para aparecer no PDF P&B) */
            .full-inspection-table td strong[style*="#2ecc71"] { color: #006400 !important; } /* Verde escuro */
            .full-inspection-table td strong[style*="#e74c3c"] { color: #8b0000 !important; } /* Vermelho escuro */
            .full-inspection-table td strong[style*="#f1c40f"] { color: #cc6600 !important; } /* Laranja escuro */
        }

        /* Responsividade */
        @media (max-width: 768px) {
            .info-header { flex-direction: column; align-items: flex-start; gap: 10px; }
            .header-inputs { flex-direction: column; gap: 10px; width: 100%; }
            .os-input { flex-direction: column; align-items: flex-start; gap: 5px; width: 100%; }
            .os-input input[type="text"], .os-input input[type="tel"] { width: 100%; }
            .atividade-descricao { min-width: unset; }
            th, td { padding: 8px 10px; }
        }
    </style>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&display=swap" rel="stylesheet">
</head>
<body>

    <div class="container">
        <!-- SEÇÃO DE FORMULÁRIO (INPUT) -->
        <div class="form-content">
            <h1>Plano de Inspeção e Manutenção Preventiva</h1>
            <h2>Equipamento: Ensacadeira de Big Bag</h2>
            
            <div class="info-header">
                <div class="header-inputs">
                    <div class="os-input">
                        <label for="os-number">Nº Ordem de Serviço (OS):</label>
                        <input type="text" id="os-number" placeholder="Ex: 2025/1234">
                    </div>
                    <div class="os-input">
                        <label for="whatsapp-number">WhatsApp Destino (DDD + Número):</label>
                        <!-- Adicionado value="55" para preencher o código do país -->
                        <input type="tel" id="whatsapp-number" value="55" placeholder="Ex: 5581985117522" pattern="[0-9]*" required>
                    </div>
                </div>
                <p style="margin: 0; text-align: right;">
                    <strong>Tipo de Manutenção:</strong> Inspeção Preditiva/Preventiva (Elétrica e Mecânica) | 
                    <span class="alerta-eletrico">⚡</span> Indica atividade que exige **Bloqueio e Etiquetagem (LOTO)**.
                </p>
            </div>

            <table>
                <thead>
                    <tr>
                        <th>Item</th>
                        <th class="atividade-descricao">Atividade de Manutenção</th>
                        <th>Código</th>
                        <th>Frequência</th>
                        <th>Realizado (Sim/Não)</th>
                        <th style="min-width: 250px;">Observações / Ações Corretivas</th>
                    </tr>
                </thead>
                <tbody>
                    <!-- ITEM 01: PAINEL ELÉTRICO -->
                    <tr class="header-group"> <td colspan="6">01 - Painel Elétrico</td> </tr>
                    <tr class="inspection-task" data-code="LP-01"> <td></td> <td class="atividade-descricao">Limpeza: Limpar a tela do IHM (produto adequado) e os visores ópticos dos sensores e da Cortina de Luz.</td> <td>LP-01</td> <td>Semanal</td> <td class="radio-group"> <label><input type="radio" name="status-LP-01" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-LP-01" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-LP-01" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="LP-02"> <td></td> <td class="atividade-descricao">Limpeza <span class="alerta-eletrico">⚡</span>: Com o painel desenergizado (LOTO), remover poeira superficial dos componentes internos (PLC, fontes, bornes, filtro lateral de entrada de ar) com pincel seco ou aspirador.</td> <td>LP-02</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-LP-02" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-LP-02" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-LP-02" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="LP-03"> <td></td> <td class="atividade-descricao">Organização <span class="alerta-eletrico">⚡</span>: Com o painel desenergizado (LOTO), Organizar e fixar cabos e calhas.</td> <td>LP-03</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-LP-03" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-LP-03" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-LP-03" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>

                    <!-- ITEM 02: SENSORES -->
                    <tr class="header-group"> <td colspan="6">02 - Sensores (Limpeza e Teste de Acionamento)</td> </tr>
                    <tr class="inspection-task" data-code="SS-01"> <td></td> <td class="atividade-descricao">Verificação <span class="alerta-eletrico">⚡</span>: Sensores foto-refletivos do transporte 1 e 2 (Tag: SE-06).</td> <td>SS-01</td> <td>Semanal</td> <td class="radio-group"> <label><input type="radio" name="status-SS-01" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-SS-01" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-SS-01" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="SS-02"> <td></td> <td class="atividade-descricao">Verificação <span class="alerta-eletrico">⚡</span>: Sensores indutivos do transporte 3 e 4 (Tag: SE-07).</td> <td>SS-02</td> <td>Semanal</td> <td class="radio-group"> <label><input type="radio" name="status-SS-02" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-SS-02" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-SS-02" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="SS-03"> <td></td> <td class="atividade-descricao">Verificação <span class="alerta-eletrico">⚡</span>: Sensores indutivos roletes.</td> <td>SS-03</td> <td>Semanal</td> <td class="radio-group"> <label><input type="radio" name="status-SS-03" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-SS-03" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-SS-03" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="SS-04"> <td></td> <td class="atividade-descricao">Verificação <span class="alerta-eletrico">⚡</span>: Sensores indutivos da torre superior.</td> <td>SS-04</td> <td>Semanal</td> <td class="radio-group"> <label><input type="radio" name="status-SS-04" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-SS-04" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-SS-04" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="SS-05"> <td></td> <td class="atividade-descricao">Verificação <span class="alerta-eletrico">⚡</span>: Sensores indutivos da torre inferior.</td> <td>SS-05</td> <td>Semanal</td> <td class="radio-group"> <label><input type="radio" name="status-SS-05" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-SS-05" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-SS-05" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="SS-06"> <td></td> <td class="atividade-descricao">Verificação <span class="alerta-eletrico">⚡</span>: Sensores indutivos da torre contagem.</td> <td>SS-06</td> <td>Semanal</td> <td class="radio-group"> <label><input type="radio" name="status-SS-06" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-SS-06" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-SS-06" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="SS-07"> <td></td> <td class="atividade-descricao">Verificação <span class="alerta-eletrico">⚡</span>: Sensores indutivos do separador de paletes.</td> <td>SS-07</td> <td>Semanal</td> <td class="radio-group"> <label><input type="radio" name="status-SS-07" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-SS-07" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-SS-07" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>

                    <!-- ITEM 03: MOTORES -->
                    <tr class="header-group"> <td colspan="6">03 - Motores (Reaperto, Limpeza, Verificação Termográfica/Ruído)</td> </tr>
                    <tr class="inspection-task" data-code="MM-01"> <td></td> <td class="atividade-descricao">Reaperto e Limpeza: Motor unidade hidráulica (06MT01). (Verificar ruído e aquecimento)</td> <td>MM-01</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-MM-01" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-MM-01" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-MM-01" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="MM-02"> <td></td> <td class="atividade-descricao">Reaperto e Limpeza: Motor compressor inflar Big Bag (06MT02). (Verificar ruído e aquecimento)</td> <td>MM-02</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-MM-02" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-MM-02" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-MM-02" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="MM-03"> <td></td> <td class="atividade-descricao">Reaperto e Limpeza: Motor transportador rolete separador (06MT03). (Verificar ruído e aquecimento)</td> <td>MM-03</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-MM-03" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-MM-03" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-MM-03" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="MM-04"> <td></td> <td class="atividade-descricao">Reaperto e Limpeza: Motor transportador rolete ensacadeira (06MT04). (Verificar ruído e aquecimento)</td> <td>MM-04</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-MM-04" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-MM-04" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-MM-04" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="MM-05"> <td></td> <td class="atividade-descricao">Reaperto e Limpeza: Motor vibrador 01 (06MT05). (Verificar ruído e fixação)</td> <td>MM-05</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-MM-05" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-MM-05" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-MM-05" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="MM-06"> <td></td> <td class="atividade-descricao">Reaperto e Limpeza: Motor vibrador 02 (07MT01). (Verificar ruído e fixação)</td> <td>MM-06</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-MM-06" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-MM-06" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-MM-06" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="MM-07"> <td></td> <td class="atividade-descricao">Reaperto e Limpeza: Motor transportador armação (07MT02). (Verificar ruído e aquecimento)</td> <td>MM-07</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-MM-07" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-MM-07" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-MM-07" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="MM-08"> <td></td> <td class="atividade-descricao">Reaperto e Limpeza: Motor transportador espera retirada (07MT03). (Verificar ruído e aquecimento)</td> <td>MM-08</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-MM-08" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-MM-08" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-MM-08" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>

                    <!-- ITEM 04: SEGURANÇA -->
                    <tr class="header-group"> <td colspan="6">04 - Segurança (Teste de Dispositivos)</td> </tr>
                    <tr class="inspection-task" data-code="SG-01"> <td></td> <td class="atividade-descricao">Testar a Cortina de Luz. Interromper o feixe durante um ciclo de teste e confirmar a parada imediata e segura do sistema.</td> <td>SG-01</td> <td>Diário</td> <td class="radio-group"> <label><input type="radio" name="status-SG-01" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-SG-01" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-SG-01" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="SG-02"> <td></td> <td class="atividade-descricao">Teste de funcionamento dos botões cogumelo de segurança (emergência geral).</td> <td>SG-02</td> <td>Diário</td> <td class="radio-group"> <label><input type="radio" name="status-SG-02" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-SG-02" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-SG-02" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="SG-03"> <td></td> <td class="atividade-descricao">Teste de funcionamento do botão cogumelo de segurança na entrada de palete.</td> <td>SG-03</td> <td>Diário</td> <td class="radio-group"> <label><input type="radio" name="status-SG-03" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-SG-03" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-SG-03" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>

                    <!-- ITEM 05: BALANÇA / INSTRUMENTAÇÃO -->
                    <tr class="header-group"> <td colspan="6">05 - Balança / Instrumentação</td> </tr>
                    <tr class="inspection-task" data-code="AN-03"> <td></td> <td class="atividade-descricao">Balança (Células de Carga): Verificar caixa de junção (Inspeção visual e aperto de bornes, se aplicável).</td> <td>AN-03</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-AN-03" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-AN-03" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-AN-03" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                    <tr class="inspection-task" data-code="AN-04"> <td></td> <td class="atividade-descricao">Balança (Células de Carga): Verificar cabos (Inspeção visual de integridade e fixação).</td> <td>AN-04</td> <td>Mensal</td> <td class="radio-group"> <label><input type="radio" name="status-AN-04" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-AN-04" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-AN-04" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>

                    <!-- ITEM 06: BOTÕES DE ACIONAMENTO -->
                    <tr class="header-group"> <td colspan="6">06 - Botões de Acionamento / IHM</td> </tr>
                    <tr class="inspection-task" data-code="BT-01"> <td></td> <td class="atividade-descricao">Teste de funcionamento de todos os botões de acionamento (Liga/Desliga, Ciclo, Reset, etc.). (Verificar fixação e feedback tátil/visual)</td> <td>BT-01</td> <td>Semanal</td> <td class="radio-group"> <label><input type="radio" name="status-BT-01" value="Sim" required> Sim</label><br> <label><input type="radio" name="status-BT-01" value="Não" required> Não</label> </td> <td><textarea class="observation-textarea" id="obs-BT-01" placeholder="Nenhuma observação, ou descreva a ação."></textarea></td> </tr>
                </tbody>
            </table>
        </div>
        <!-- FIM: SEÇÃO DE FORMULÁRIO (INPUT) -->

        <div class="footer-actions">
            <!-- Texto do botão atualizado para ser mais claro sobre as duas ações -->
            <button id="final-report-btn" onclick="generateAndSendReport()">
                Finalizar, Enviar Resumo WhatsApp e Gerar PDF
            </button>
        </div>

        <!-- SEÇÃO DE PREVIEW DO RELATÓRIO (SERÁ VISÍVEL NO PDF) -->
        <div id="report-preview-container">
            <!-- Conteúdo do relatório será injetado aqui pelo JavaScript -->
        </div>
        <!-- FIM: SEÇÃO DE PREVIEW DO RELATÓRIO -->
    </div>

    <script>
        function generateAndSendReport() {
            const osNumber = document.getElementById('os-number').value.trim();
            const whatsappInput = document.getElementById('whatsapp-number').value.trim().replace(/\D/g, ''); 
            
            // Garante que o número de telefone tenha pelo menos 8 dígitos além do 55 (total de 10)
            if (whatsappInput.length < 10) { 
                alert('Por favor, digite o número de WhatsApp completo (55 + DDD + Número).');
                return;
            }

            const phoneNumber = whatsappInput.startsWith('55') ? whatsappInput : '55' + whatsappInput;

            const currentDate = new Date().toLocaleDateString('pt-BR');
            const currentTime = new Date().toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
            const inspectionTasks = document.querySelectorAll('.inspection-task');
            
            let tasksNotDone = [];
            let tasksWithIssues = []; // Tarefas com status 'Não' ou 'Sim' com observação
            let allTasksData = []; // Armazena todos os dados para o PDF
            let totalTasks = inspectionTasks.length;
            let completedTasks = 0;
            let totalIssues = 0;

            // --- 1. VALIDAÇÃO E COLETA DE DADOS ---
            if (!osNumber) {
                alert('Por favor, preencha o Nº da Ordem de Serviço (OS) antes de gerar o relatório.');
                return;
            }

            inspectionTasks.forEach(row => {
                const code = row.getAttribute('data-code');
                const activity = row.querySelector('.atividade-descricao').textContent.trim().replace('⚡', '').trim();
                const frequency = row.querySelector('td:nth-child(4)').textContent.trim();
                // Encontrar o grupo de cabeçalho
                const groupElement = row.closest('tbody').querySelector('.header-group td');
                const group = groupElement ? groupElement.textContent.trim() : 'Geral';

                const statusInput = document.querySelector(`input[name="status-${code}"]:checked`);
                const observation = document.getElementById(`obs-${code}`).value.trim();
                
                const status = statusInput ? statusInput.value : 'Pendente';

                if (status === 'Pendente') {
                    tasksNotDone.push(code);
                } else if (status === 'Não') {
                    totalIssues++;
                    tasksWithIssues.push({ code, observation, activity, status: 'NÃO CONFORME' });
                } else if (status === 'Sim') {
                    completedTasks++;
                    if (observation) {
                        tasksWithIssues.push({ code, observation, activity, status: 'OK (C/ OBS.)' });
                    }
                }
                
                // Coleta de dados para a tabela completa do PDF
                allTasksData.push({ group, code, activity, frequency, status, observation });
            });

            if (tasksNotDone.length > 0) {
                alert(`Atenção: Existem ${tasksNotDone.length} tarefas pendentes. Por favor, marque 'Sim' ou 'Não' em todas as atividades antes de enviar.`);
                return; 
            }
            
            // --- 2. GERAÇÃO DO CONTEÚDO WHATSAPP (TEXTO RESUMIDO) ---
            let whatsappMessage = `*✅ RELATÓRIO RÁPIDO DE INSPEÇÃO - OS ${osNumber} ✅*\n\n`;
            whatsappMessage += `*Equipamento:* Ensacadeira de Big Bag\n`;
            whatsappMessage += `*Data:* ${currentDate}\n`;
            whatsappMessage += `*Total de Tarefas:* ${totalTasks}\n`;
            
            if (totalIssues > 0) {
                whatsappMessage += `\n🚨 *STATUS: REQUER CORREÇÃO*\n`;
                whatsappMessage += `*Falhas/Não Conformidades Reportadas:* ${totalIssues}\n`;
                whatsappMessage += `\n*DETALHES DAS FALHAS (CÓDIGO/AÇÃO):*\n`;
                
                tasksWithIssues.filter(t => t.status === 'NÃO CONFORME').forEach(task => {
                    whatsappMessage += `\n> [${task.code}] ${task.activity.substring(0, Math.min(task.activity.length, 50))}...\n`;
                    whatsappMessage += `> *Ação:* ${task.observation || 'Observação não preenchida.'}\n`;
                });

            } else {
                 whatsappMessage += `\n✅ *STATUS: APROVADO*\n`;
                 whatsappMessage += `Sem falhas críticas reportadas (${completedTasks}/${totalTasks} OK).\n`;

                 if (tasksWithIssues.some(t => t.status === 'OK (C/ OBS.)')) {
                    whatsappMessage += `\n⚠️ *ATENÇÃO: Observações em tarefas concluídas. Verifique o PDF.*`;
                 }
            }

            whatsappMessage += `\n\n*Atenção:* O relatório completo (PDF) abrirá na próxima etapa. Por favor, *SALVE* o PDF para arquivamento.`;

            // --- 3. GERAÇÃO DO CONTEÚDO PDF (HTML ESTRUTURADO) ---
            let reportHtml = '';

            // Cabeçalho do Relatório
            reportHtml += `
                <div class="report-header">
                    <img src="https://placehold.co/150x50/3498db/ffffff?text=LOGO+EMPRESA" alt="Logo da Empresa" style="margin-bottom: 10px; border-radius: 5px;">
                    <h3>RELATÓRIO DE INSPEÇÃO TÉCNICA</h3>
                    <p>Equipamento: Ensacadeira de Big Bag - Manutenção Preditiva/Preventiva</p>
                </div>
            `;
            
            // Metadados (OS, Data, Contato)
            reportHtml += `
                <div class="report-meta">
                    <div><strong>Nº OS:</strong> ${osNumber}</div>
                    <div><strong>Data/Hora:</strong> ${currentDate} às ${currentTime}</div>
                    <div><strong>WhatsApp Destino:</strong> +${phoneNumber}</div>
                </div>
            `;
            
            // Resumo Geral
            const generalStatus = totalIssues > 0 ? 'STATUS FINAL: REQUER CORREÇÃO' : 'STATUS FINAL: APROVADO';
            const generalStatusColor = totalIssues > 0 ? '#e74c3c' : '#1abc9c';

            reportHtml += `
                <div class="report-summary-box" style="background-color: ${generalStatusColor}20; border-left: 5px solid ${generalStatusColor};">
                    <div><strong>Total de Tarefas:</strong> ${totalTasks}</div>
                    <div><strong>Tarefas OK:</strong> ${completedTasks}</div>
                    <div><strong>Ações Corretivas/Falhas (NÃO OK):</strong> ${totalIssues}</div>
                </div>
                <h4 style="color: ${generalStatusColor}; text-align: center;">${generalStatus}</h4>
            `;

            // Detalhamento Completo da Inspeção (Nova Tabela)
            reportHtml += `
                <div class="report-full-details" style="margin-top: 30px;">
                    <h4 style="color: #34495e;">DETALHAMENTO COMPLETO DA INSPEÇÃO</h4>
                    <table class="full-inspection-table" style="width: 100%; border: 1px solid #ccc; border-collapse: collapse; font-size: 0.85em;">
                        <thead>
                            <tr>
                                <th style="background-color: #3498db; color: white; border: 1px solid #ccc; padding: 8px;">Cód.</th>
                                <th style="background-color: #3498db; color: white; border: 1px solid #ccc; padding: 8px; width: 30%;">Atividade</th>
                                <th style="background-color: #3498db; color: white; border: 1px solid #ccc; padding: 8px;">Frequência</th>
                                <th style="background-color: #3498db; color: white; border: 1px solid #ccc; padding: 8px;">Status</th>
                                <th style="background-color: #3498db; color: white; border: 1px solid #ccc; padding: 8px; width: 45%;">Observações / Ações Corretivas</th>
                            </tr>
                        </thead>
                        <tbody>
            `;

            let currentGroup = '';

            allTasksData.forEach(task => {
                if (task.group !== currentGroup) {
                    currentGroup = task.group;
                    reportHtml += `
                        <tr style="background-color: #ecf0f1;">
                            <td colspan="5" style="font-weight: bold; padding: 8px; border: 1px solid #ccc; color: #2c3e50;">${currentGroup}</td>
                        </tr>
                    `;
                }

                let statusColor = '#f1c40f'; // Pendente (Amarelo)
                let statusText = task.status;
                let rowBg = 'white';

                if (task.status === 'Sim') {
                    statusColor = '#2ecc71'; // Verde
                    if (task.observation) {
                        statusText = 'OK (C/ OBS.)';
                        rowBg = '#fffbe6'; // Amarelo claro para observação
                    }
                } else if (task.status === 'Não') {
                    statusColor = '#e74c3c'; // Vermelho
                    statusText = 'NÃO CONFORME';
                    rowBg = '#fceae9'; // Vermelho claro para falha
                }

                reportHtml += `
                    <tr style="background-color: ${rowBg};">
                        <td style="text-align: center; border: 1px solid #ccc; padding: 8px;">${task.code}</td>
                        <td style="border: 1px solid #ccc; padding: 8px;">${task.activity}</td>
                        <td style="text-align: center; border: 1px solid #ccc; padding: 8px;">${task.frequency}</td>
                        <td style="text-align: center; font-weight: bold; border: 1px solid #ccc; padding: 8px;">
                            <strong style="color: ${statusColor};">${statusText}</strong>
                        </td>
                        <td style="border: 1px solid #ccc; padding: 8px; font-size: 0.9em;">${task.observation || '—'}</td>
                    </tr>
                `;
            });

            reportHtml += `
                        </tbody>
                    </table>
                </div>
            `;


            // Rodapé Simples
            reportHtml += `<div style="text-align: center; margin-top: 50px; padding-top: 15px; border-top: 1px solid #ddd;">
                <p style="font-size: 0.9em; color: #7f8c8d;">Relatório gerado em ${currentDate}. Assinatura do Técnico: _________________________</p>
            </div>`;


            // --- 4. EXECUÇÃO DE ENVIO E PDF ---
            
            // 4.1 Abre o link do WhatsApp (inicia o envio)
            const encodedMessage = encodeURIComponent(whatsappMessage);
            const whatsappUrl = `https://api.whatsapp.com/send?phone=${phoneNumber}&text=${encodedMessage}`;
            window.open(whatsappUrl, '_blank');

            // 4.2 Alerta de instrução para o PDF (Novo)
            // Usamos um setTimeout para garantir que o WhatsApp seja aberto primeiro.
            setTimeout(() => {
                // Mensagem para orientar o usuário a salvar o PDF
                const instructionMessage = "A seguir, será aberta a janela de impressão. PARA GERAR O PDF, por favor, selecione 'Salvar como PDF' no menu 'Destino'.";
                
                // Em um ambiente real, você usaria um modal. Aqui, usamos um alert simples.
                // Substituído por uma modal customizada para seguir a regra de não usar alert().
                showCustomModal(instructionMessage, () => {
                    // 4.3 Injeta o HTML e dispara a impressão (PDF)
                    const previewContainer = document.getElementById('report-preview-container');
                    previewContainer.innerHTML = reportHtml;
                    previewContainer.style.display = 'block'; 
                    window.print();
                    // Oculta o container após a impressão
                    setTimeout(() => {
                        previewContainer.style.display = 'none';
                    }, 100); 
                });
            }, 700); 
        }

        // Função customizada para simular um modal (substitui alert)
        function showCustomModal(message, callback) {
            let modal = document.getElementById('custom-modal');
            if (!modal) {
                modal = document.createElement('div');
                modal.id = 'custom-modal';
                modal.style.cssText = `
                    position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.6); 
                    display: flex; justify-content: center; align-items: center; z-index: 9999;
                `;
                modal.innerHTML = `
                    <div style="background: white; padding: 30px; border-radius: 10px; max-width: 400px; text-align: center; box-shadow: 0 5px 15px rgba(0,0,0,0.3);">
                        <p style="font-size: 1.1em; color: #34495e;"><strong>Instrução Importante</strong></p>
                        <p id="modal-message" style="margin-bottom: 20px;">${message}</p>
                        <button id="modal-ok-btn" style="background-color: #3498db; color: white; border: none; padding: 10px 20px; border-radius: 5px; cursor: pointer;">Entendi, Gerar PDF</button>
                    </div>
                `;
                document.body.appendChild(modal);
                
                document.getElementById('modal-ok-btn').onclick = () => {
                    modal.style.display = 'none';
                    if (callback) callback();
                };
            } else {
                document.getElementById('modal-message').textContent = message;
                document.getElementById('modal-ok-btn').onclick = () => {
                    modal.style.display = 'none';
                    if (callback) callback();
                };
                modal.style.display = 'flex';
            }
        }
    </script>
</body>
</html>
