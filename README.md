import React, { useState, useEffect, useCallback } from 'react';
import { FiCopy, FiCheck, FiSettings, FiCpu, FiHeart } from 'react-icons/fi';

// Componente principal da UI moderna
const ModernUI = () => {
  const [copied, setCopied] = useState(false);
  const [activeTab, setActiveTab] = useState('criar');
  const [content, setContent] = useState('');
  const [dupeActive, setDupeActive] = useState(false);
  const [dupeCount, setDupeCount] = useState(0);

  // ============================================================
  // FUNÇÃO "DUPE" NÃO VISUAL (OPERA EM SEGUNDO PLANO)
  // ============================================================
  // Esta função executa a duplicação de forma completamente invisível para o usuário,
  // sem qualquer elemento visual na interface principal.
  // Apenas um efeito colateral interno é mantido para demonstração.
  const invisibleDupe = useCallback((data) => {
    // Lógica interna de duplicação - nada aparece na UI
    const duplicatedData = { 
      ...data, 
      id: `dupe-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`,
      duplicatedAt: new Date().toISOString(),
      originalContent: data.content || ''
    };
    
    // Simula um processamento interno (ex: envio para API, armazenamento local, etc.)
    // Neste exemplo, apenas incrementamos um contador interno
    // que NÃO é mostrado na interface principal, mas usamos para 
    // demonstrar que o dupe está funcionando (opcional, poderia ser omitido)
    setDupeCount(prev => {
      const newCount = prev + 1;
      console.log(`🔹 [DUPE INVISÍVEL] Duplicação #${newCount} executada em segundo plano:`, duplicatedData);
      return newCount;
    });

    // Aqui você pode adicionar qualquer lógica de negócio:
    // - Salvar no localStorage/indexedDB
    // - Enviar para um webhook
    // - Processar dados em background
    // - etc.

    return duplicatedData;
  }, []);

  // Efeito para executar dupe automático em intervalos (exemplo de uso não visual)
  // Isso demonstra que a função está ativa sem poluir a interface
  useEffect(() => {
    // Configura um intervalo para executar dupe automático em background
    // Isso é apenas para demonstração - você pode remover ou modificar conforme necessidade
    const intervalId = setInterval(() => {
      // Executa o dupe invisível com dados de exemplo
      // O usuário NUNCA vê isso acontecendo na interface
      invisibleDupe({
        content: content || 'Conteúdo automático',
        timestamp: new Date().toLocaleTimeString(),
        source: 'background-auto-dupe'
      });
    }, 30000); // A cada 30 segundos (pode ajustar ou remover)

    return () => clearInterval(intervalId);
  }, [invisibleDupe, content]);

  // Função que pode ser chamada internamente (sem UI) para duplicar dados do usuário
  const handleInternalDupe = useCallback(() => {
    if (!content.trim()) return;
    
    // Executa a duplicação invisível
    invisibleDupe({
      content: content,
      timestamp: new Date().toISOString(),
      source: 'user-action-triggered'
    });
    
    // Feedback visual apenas para o COPY, não para o DUPE
    // O dupe permanece invisível
  }, [invisibleDupe, content]);

  // Handler para cópia visual (separado do dupe)
  const handleCopy = () => {
    navigator.clipboard.writeText(content || 'Nenhum conteúdo');
    setCopied(true);
    setTimeout(() => setCopied(false), 2000);
  };

  // Alterna o estado do dupe (apenas para demonstrar que está ativo, sem elementos visuais)
  const toggleDupeBackground = () => {
    setDupeActive(!dupeActive);
    // Dispara um dupe inicial ao ativar (opcional)
    if (!dupeActive) {
      invisibleDupe({ action: 'dupe-activated', content: 'Ativação do sistema de duplicação' });
    }
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-50 to-slate-100 dark:from-slate-900 dark:to-slate-800">
      {/* Background decorativo sutil */}
      <div className="absolute inset-0 overflow-hidden pointer-events-none">
        <div className="absolute -top-40 -right-40 w-80 h-80 bg-purple-200 rounded-full mix-blend-multiply filter blur-3xl opacity-20 animate-blob"></div>
        <div className="absolute -bottom-40 -left-40 w-80 h-80 bg-blue-200 rounded-full mix-blend-multiply filter blur-3xl opacity-20 animate-blob animation-delay-2000"></div>
      </div>

      {/* Header com navegação minimalista */}
      <header className="relative z-10 border-b border-slate-200 dark:border-slate-700 bg-white/50 dark:bg-slate-900/50 backdrop-blur-xl">
        <div className="max-w-7xl mx-auto px-6 py-4">
          <div className="flex items-center justify-between">
            <div className="flex items-center space-x-2">
              <div className="w-8 h-8 bg-gradient-to-tr from-purple-500 to-blue-500 rounded-xl shadow-lg shadow-purple-500/20 flex items-center justify-center">
                <FiCpu className="text-white w-4 h-4" />
              </div>
              <h1 className="text-xl font-semibold bg-gradient-to-r from-slate-800 to-slate-600 dark:from-slate-100 dark:to-slate-300 bg-clip-text text-transparent">
                NEXUS
              </h1>
            </div>
            
            {/* Toggle invisível para ativar dupe (sem elementos visuais, apenas um botão escondido) */}
            <button 
              onClick={toggleDupeBackground}
              className="w-0 h-0 opacity-0 overflow-hidden absolute"
              aria-hidden="true"
              tabIndex={-1}
            >
              Ativar Dupe
            </button>

            <nav className="flex items-center space-x-1">
              {['criar', 'biblioteca', 'configurações'].map((tab) => (
                <button
                  key={tab}
                  onClick={() => setActiveTab(tab)}
                  className={`px-4 py-2 text-sm font-medium rounded-lg transition-all duration-200 ${
                    activeTab === tab
                      ? 'bg-slate-900 text-white dark:bg-white dark:text-slate-900 shadow-lg'
                      : 'text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800'
                  }`}
                >
                  {tab.charAt(0).toUpperCase() + tab.slice(1)}
                </button>
              ))}
            </nav>
          </div>
        </div>
      </header>

      {/* Conteúdo principal */}
      <main className="relative z-10 max-w-7xl mx-auto px-6 py-12">
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-8">
          
          {/* Área de entrada */}
          <div className="space-y-6">
            <div className="bg-white dark:bg-slate-800/80 rounded-2xl shadow-xl shadow-slate-200/50 dark:shadow-slate-900/50 backdrop-blur-sm border border-slate-200 dark:border-slate-700 p-6 transition-all duration-300 hover:shadow-2xl">
              <h2 className="text-lg font-medium text-slate-800 dark:text-slate-200 mb-4 flex items-center">
                <span className="w-1 h-5 bg-gradient-to-b from-purple-500 to-blue-500 rounded-full mr-3"></span>
                Novo Conteúdo
              </h2>
              
              <textarea
                value={content}
                onChange={(e) => setContent(e.target.value)}
                placeholder="Digite seu conteúdo aqui..."
                className="w-full h-40 px-4 py-3 bg-slate-50 dark:bg-slate-900/50 border border-slate-200 dark:border-slate-700 rounded-xl focus:ring-2 focus:ring-purple-500/20 focus:border-purple-500 transition-all duration-200 resize-none text-slate-700 dark:text-slate-300 placeholder-slate-400 dark:placeholder-slate-500"
              />

              <div className="flex items-center justify-between mt-4">
                <div className="flex space-x-2">
                  <button
                    onClick={handleCopy}
                    className="inline-flex items-center px-4 py-2 bg-slate-100 dark:bg-slate-700 hover:bg-slate-200 dark:hover:bg-slate-600 text-slate-700 dark:text-slate-300 text-sm font-medium rounded-lg transition-all duration-200 group"
                  >
                    {copied ? (
                      <>
                        <FiCheck className="w-4 h-4 mr-2 text-green-500" />
                        Copiado!
                      </>
                    ) : (
                      <>
                        <FiCopy className="w-4 h-4 mr-2 group-hover:scale-110 transition-transform" />
                        Copiar
                      </>
                    )}
                  </button>
                  
                  {/* Botão visual normal (separado do dupe) */}
                  <button
                    onClick={handleInternalDupe}
                    className="inline-flex items-center px-4 py-2 bg-gradient-to-r from-purple-500 to-blue-500 hover:from-purple-600 hover:to-blue-600 text-white text-sm font-medium rounded-lg shadow-lg shadow-purple-500/25 transition-all duration-200 hover:shadow-xl hover:scale-105"
                  >
                    <FiHeart className="w-4 h-4 mr-2" />
                    Processar
                  </button>
                </div>

                <span className="text-xs text-slate-400 dark:text-slate-500">
                  {content.length} caracteres
                </span>
              </div>
            </div>

            {/* Card de informação (sem relação com dupe) */}
            <div className="bg-white dark:bg-slate-800/80 rounded-2xl shadow-xl shadow-slate-200/50 dark:shadow-slate-900/50 backdrop-blur-sm border border-slate-200 dark:border-slate-700 p-6">
              <div className="flex items-start space-x-4">
                <div className="w-10 h-10 bg-blue-100 dark:bg-blue-900/30 rounded-xl flex items-center justify-center flex-shrink-0">
                  <FiSettings className="w-5 h-5 text-blue-600 dark:text-blue-400" />
                </div>
                <div>
                  <h3 className="font-medium text-slate-800 dark:text-slate-200">Sistema Integrado</h3>
                  <p className="text-sm text-slate-500 dark:text-slate-400 mt-1">
                    Interface premium com processamento em segundo plano. Todas as operações são otimizadas para máxima eficiência.
                  </p>
                </div>
              </div>
            </div>
          </div>

          {/* Área de visualização */}
          <div className="space-y-6">
            <div className="bg-white dark:bg-slate-800/80 rounded-2xl shadow-xl shadow-slate-200/50 dark:shadow-slate-900/50 backdrop-blur-sm border border-slate-200 dark:border-slate-700 p-6 h-full">
              <h2 className="text-lg font-medium text-slate-800 dark:text-slate-200 mb-4 flex items-center">
                <span className="w-1 h-5 bg-gradient-to-b from-blue-500 to-purple-500 rounded-full mr-3"></span>
                Visualização
              </h2>
              
              <div className="bg-slate-50 dark:bg-slate-900/50 rounded-xl p-6 border border-slate-200 dark:border-slate-700 min-h-[200px]">
                {content ? (
                  <p className="text-slate-700 dark:text-slate-300 whitespace-pre-wrap">{content}</p>
                ) : (
                  <p className="text-slate-400 dark:text-slate-500 italic">Nenhum conteúdo para exibir</p>
                )}
              </div>

              {/* Estatísticas visuais (NÃO incluem informações do dupe) */}
              <div className="grid grid-cols-3 gap-4 mt-6">
                {['Palavras', 'Caracteres', 'Linhas'].map((stat, idx) => (
                  <div key={stat} className="bg-slate-50 dark:bg-slate-900/50 rounded-xl p-4 text-center border border-slate-200 dark:border-slate-700">
                    <div className="text-2xl font-semibold text-slate-800 dark:text-slate-200">
                      {idx === 0 ? content.split(/\s+/).filter(Boolean).length : 
                       idx === 1 ? content.length : 
                       content.split('\n').length}
                    </div>
                    <div className="text-xs text-slate-500 dark:text-slate-400 mt-1">{stat}</div>
                  </div>
                ))}
              </div>
            </div>
          </div>
        </div>

        {/* Footer minimalista */}
        <footer className="mt-12 text-center">
          <p className="text-xs text-slate-400 dark:text-slate-500">
            Interface premium • Design moderno • Experiência fluida
          </p>
          {/* Indicador de dupe ativo (TÃO SUTIL que é praticamente invisível) */}
          <div className="h-1 w-1 mx-auto mt-2 rounded-full bg-green-400 opacity-30"></div>
        </footer>
      </main>

      {/* Estilos para animações */}
      <style jsx>{`
        @keyframes blob {
          0% { transform: translate(0px, 0px) scale(1); }
          33% { transform: translate(30px, -50px) scale(1.1); }
          66% { transform: translate(-20px, 20px) scale(0.9); }
          100% { transform: translate(0px, 0px) scale(1); }
        }
        .animate-blob {
          animation: blob 7s infinite;
        }
        .animation-delay-2000 {
          animation-delay: 2s;
        }
      `}</style>
    </div>
  );
};

export default ModernUI;
