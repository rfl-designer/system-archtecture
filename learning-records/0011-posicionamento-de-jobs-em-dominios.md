# Posicionamento de Jobs em arquitetura por domínios

Ficou estabelecido que Jobs pertencentes a um único domínio ficam em `app/Domains/{Domain}/Jobs/`, enquanto Jobs que tocam múltiplos domínios ficam em `app/Jobs/` como preocupação cross-cutting. Também ficou registrado que Job é transporte assíncrono, não o dono principal da regra de negócio: ele normalmente delega para uma Action ou Service do domínio, ou pode ser substituído por um Listener com `ShouldQueue` quando for reação a evento.

**Implications:** Em futuras lições e revisões de arquitetura, avaliar Jobs primeiro pela pergunta “pertence claramente a um domínio?”; se não pertencer, considerar `app/Jobs/`, um domínio de reporting/analytics real, ou um Listener enfileirado.
