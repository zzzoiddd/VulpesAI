// ==UserScript==
// @name         Puter.js AI Assistant - UI Discrete
// @namespace    https://github.com/seu-usuario
// @version      1.0.0
// @description  Assistente AI com botão discreto "Docked"
// @author       Java Lee & Você
// @match        *://*/*
// @grant        GM_addStyle
// @run-at       document-body
// ==/UserScript==

(function() {
    'use strict';

    class AssistantUI {
        constructor() {
            this.state = {
                isOpen: false,
                isHovered: false
            };
            this.init();
        }

        init() {
            // Criamos o container host
            this.host = document.createElement('div');
            this.host.id = 'puter-ai-host';
            document.body.appendChild(this.host);

            // Shadow DOM para isolar nosso CSS do site
            // Isso evita conflitos de estilo
            this.shadow = this.host.attachShadow({ mode: 'open' });
            
            this.injectStyles();
            this.render();
            this.bindEvents();
        }

        injectStyles() {
            const css = `
                :host {
                    --btn-size: 40px;
                    --btn-active-size: 50px;
                    --primary-color: #6366f1;
                    --glass-bg: rgba(255, 255, 255, 0.1);
                    --glass-border: rgba(255, 255, 255, 0.2);
                    z-index: 999999;
                    position: fixed;
                    top: 50%;
                    right: 0;
                    transform: translateY(-50%);
                    font-family: system-ui, -apple-system, sans-serif;
                }

                /* Container principal do botão */
                .trigger-dock {
                    width: var(--btn-size);
                    height: 80px; /* Mais alto que largo para parecer uma "aba" */
                    background: var(--glass-bg);
                    backdrop-filter: blur(8px);
                    border: 1px solid var(--glass-border);
                    border-right: none;
                    border-radius: 12px 0 0 12px;
                    cursor: pointer;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
                    box-shadow: -2px 0 10px rgba(0,0,0,0.1);
                    opacity: 0.4; /* Bem transparente em standby */
                    transform: translateX(10px); /* Levemente escondido */
                }

                /* Estado: Hover (Acordando) */
                .trigger-dock:hover {
                    width: 50px;
                    opacity: 1;
                    background: rgba(99, 102, 241, 0.9); /* Cor sólida ao focar */
                    transform: translateX(0);
                    box-shadow: -4px 0 20px rgba(99, 102, 241, 0.4);
                }

                /* Ícone */
                .icon {
                    width: 24px;
                    height: 24px;
                    fill: white;
                    transition: transform 0.3s ease;
                }

                .trigger-dock:hover .icon {
                    transform: scale(1.1) rotate(-10deg);
                }

                /* Janela do Chat (Escondida inicialmente) */
                .chat-window {
                    position: fixed;
                    bottom: 20px;
                    right: 80px; /* Distância do botão */
                    width: 350px;
                    height: 500px;
                    background: #1e1e2e;
                    border-radius: 16px;
                    box-shadow: 0 10px 40px rgba(0,0,0,0.3);
                    opacity: 0;
                    visibility: hidden;
                    transform: translateY(20px) scale(0.95);
                    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
                    border: 1px solid rgba(255,255,255,0.1);
                    display: flex;
                    flex-direction: column;
                    overflow: hidden;
                }

                /* Estado: Chat Aberto */
                .chat-window.active {
                    opacity: 1;
                    visibility: visible;
                    transform: translateY(0) scale(1);
                }

                /* Header do Chat */
                .chat-header {
                    padding: 15px;
                    background: rgba(255,255,255,0.05);
                    border-bottom: 1px solid rgba(255,255,255,0.1);
                    color: white;
                    font-weight: 600;
                    display: flex;
                    justify-content: space-between;
                }
                
                .close-btn {
                    cursor: pointer;
                    opacity: 0.6;
                }
                .close-btn:hover { opacity: 1; }

                /* Area de conteudo placeholder */
                .chat-content {
                    flex: 1;
                    padding: 20px;
                    color: #a0a0b0;
                    font-size: 14px;
                }
            `;
            
            const style = document.createElement('style');
            style.textContent = css;
            this.shadow.appendChild(style);
        }

        render() {
            // SVG simples de um robô
            const robotIcon = `
                <svg class="icon" viewBox="0 0 24 24">
                    <path d="M12 2a2 2 0 0 1 2 2c0 .74-.4 1.39-1 1.73V7h1a7 7 0 0 1 7 7h1a1 1 0 0 1 1 1v3a1 1 0 0 1-1 1h-1v1a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-1H2a1 1 0 0 1-1-1v-3a1 1 0 0 1 1-1h1a7 7 0 0 1 7-7h1V5.73c-.6-.34-1-.99-1-1.73a2 2 0 0 1 2-2M7.5 13A2.5 2.5 0 1 0 5 15.5 2.5 2.5 0 0 0 7.5 13m9 0a2.5 2.5 0 1 0-2.5 2.5 2.5 2.5 0 0 0 2.5-2.5"/>
                </svg>
            `;

            const html = `
                <div class="trigger-dock" title="Abrir Assistente IA">
                    ${robotIcon}
                </div>
                
                <div class="chat-window">
                    <div class="chat-header">
                        <span>🤖 AI Assistant</span>
                        <span class="close-btn">×</span>
                    </div>
                    <div class="chat-content">
                        Aqui vai o seu chat do Puter.js...
                    </div>
                </div>
            `;

            // Usamos innerHTML no shadow root com segurança pois é conteúdo estático nosso
            const wrapper = document.createElement('div');
            wrapper.innerHTML = html;
            this.shadow.appendChild(wrapper);

            // Cache de elementos
            this.elements = {
                dock: this.shadow.querySelector('.trigger-dock'),
                window: this.shadow.querySelector('.chat-window'),
                close: this.shadow.querySelector('.close-btn')
            };
        }

        bindEvents() {
            // Toggle do chat
            this.elements.dock.addEventListener('click', () => this.toggleChat());
            this.elements.close.addEventListener('click', () => this.toggleChat(false));
        }

        toggleChat(forceState) {
            this.state.isOpen = forceState !== undefined ? forceState : !this.state.isOpen;
            
            if (this.state.isOpen) {
                this.elements.window.classList.add('active');
                // Opcional: Esconder o dock quando aberto
                this.elements.dock.style.opacity = '0';
                this.elements.dock.style.pointerEvents = 'none';
            } else {
                this.elements.window.classList.remove('active');
                // Restaurar o dock
                this.elements.dock.style.opacity = '';
                this.elements.dock.style.pointerEvents = '';
            }
        }
    }

    // Inicialização segura
    if (document.body) {
        new AssistantUI();
    } else {
        document.addEventListener('DOMContentLoaded', () => new AssistantUI());
    }
})();
