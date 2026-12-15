> **Atualização de dezembro de 2026:** a versão 6.0 volta a ser o app completo e é distribuída pelo [GitHub Releases](https://github.com/midhunhk/message-counter/releases/latest). A página no Google Play foi removida. Veja a [página em inglês](Permissions) para a situação atual.

Eficaz de Março de 2019, o Google Play restringe o [Uso de SMS ou de Registo de Chamadas grupos de permissão](https://support.google.com/googleplay/android-developer/answer/9047303).
No intuito de cumprir com estas políticas, tivemos que remover a funcionalidade principal do aplicativo, que é distribuído através do Google Play Store.

Note que esta restrição é aplicável a todos os aplicativos distribuídos no Google Play, incluindo outras contador de mensagens apps.

### Possibilidades Exploradas
Exploramos as seguintes possibilidades para ir para a frente.
 - Parar o desenvolvimento e suporte do aplicativo totalmente
 - Distribuir através de outros canais de distribuição, desde que essa restrição é apenas para o Google Play

### Fundo
O mais recente Google Play Políticas de estado:
> Você deve apenas acessar o Registo de Chamadas ou SMS permissões para permitir que seu aplicativo do núcleo de funcionalidade.
> Funcionalidade principal é o propósito principal do aplicativo. É a característica mais proeminente documentada e divulgada na descrição do aplicativo

O Google faz prever cenários excepcionais, mediante o qual a exceção temporária para aplicativos que não são padrão do SMS, Telefone ou Assistente manipuladores pode ser dado quando:

 - Utilização da autorização no núcleo funcionalidade do aplicativo para os usuários
 - Não há atualmente nenhum método alternativo para fornecer a funcionalidade principal

Excepcional usa listados pelo Google inclui o ID do Chamador, a detecção de spam e bloqueio de

### A remoção do Google Play
Embora nós preenchido em formulário, informando que o acesso a SMS é uma funcionalidade principal do aplicativo, este não foi aprovado, pois não faz parte dos cenários excepcionais relacionados. Portanto, o aplicativo foi removido da Google Play Store em Março de 2019.

### Situação Atual
A fim de cumprir com o Google Play, o aplicativo enviados para o Google Play Store não contêm a funcionalidade principal do aplicativo. Em vez disso, o recurso de atualizações e correções de bugs através alternativo de distribuição de fontes. Clique [aqui](https://github.com/midhunhk/message-counter/wiki/Alternate-Sources) para visitar a fontes alternativas.

### Ler Mais
 - https://support.google.com/googleplay/android-developer/answer/9047303
 - https://proandroiddev.com/no-more-sms-call-log-permissions-now-what-9b8226de7827