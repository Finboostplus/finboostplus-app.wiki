A revisão de código no **FinBoost+** é parte essencial do processo de desenvolvimento.  
Ela garante qualidade, mantém padrões consistentes e promove aprendizado entre os membros da equipe.

---

### Objetivos da Revisão de Código
- **Manter qualidade** e evitar regressões.
- **Identificar problemas** de performance, segurança ou legibilidade.
- **Garantir consistência** com padrões do projeto.
- **Promover colaboração** e troca de conhecimento entre desenvolvedores.

---

### Checklist do Revisor

#### Frontend
- [ ] Componentes seguem padrões do projeto.
- [ ] Props têm **PropTypes** ou tipagem (TypeScript, se aplicável).
- [ ] Testes cobrem funcionalidades principais.
- [ ] CSS é responsivo e segue o design system.
- [ ] Não há `console.log` ou código comentado desnecessário.
- [ ] Imports organizados e sem não utilizados.

#### Backend
- [ ] Endpoints seguem convenções REST.
- [ ] Há validação de entrada adequada.
- [ ] Tratamento de erros é consistente.
- [ ] Há testes unitários e de integração.
- [ ] Classes e métodos documentados com JavaDoc quando necessário.
- [ ] Segurança e autenticação consideradas.

---

### Checklist do Autor (antes de abrir o PR)
- [ ] Testei localmente e funciona.
- [ ] Adicionei ou atualizei testes.
- [ ] Atualizei documentação, se necessário.
- [ ] Código passou no **lint** e nas ferramentas de formatação.
- [ ] Commits seguem padrão definido no projeto.
- [ ] Pull Request contém descrição clara das alterações.

---

### Boas Práticas
- **Commits pequenos e descritivos** facilitam revisão.
- Evitar Pull Requests muito grandes — separe mudanças em partes menores.
- Responder e implementar feedback rapidamente.
- Discutir mudanças complexas antes de codar (via Issue ou comentário no PR).

---

**Relacionado:**  
[Boas Práticas de Desenvolvimento](./Boas-Praticas-de-Desenvolvimento) | [Padrões de Código](./Padroes-de-Codigo) | [Fluxo de Git e Branches](./Fluxo-de-Git-e-Branches)
