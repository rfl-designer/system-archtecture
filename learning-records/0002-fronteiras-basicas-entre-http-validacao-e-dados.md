# Fronteiras básicas entre HTTP, validação e dados

O usuário demonstrou entender que controller deve lidar principalmente com request/response HTTP, que Form Request valida e declara obrigatoriedade dos dados de entrada, e que DTO transporta dados para uso em outra parte do código. Ainda há um ponto de aprofundamento importante: decidir quando consultas Eloquent podem ficar no controller e quando devem virar scopes, query objects, actions ou services.
