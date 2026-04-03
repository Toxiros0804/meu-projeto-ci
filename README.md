Durante a execução do pipeline com o act é possível observar no terminal que os jobs testes-unitarios e scan-de-seguranca iniciam logo após a finalização do setup-e-lint.

Ambos aparecem sendo executados simultaneamente com logs intercalados e cada um rodando em contêineres Docker diferentes criados pelo act.

Isso comprova o paralelismo porque o GitHub Actions executa jobs independentes ao mesmo tempo quando não existe dependência entre eles.

No DAG configurado, ambos dependem apenas do setup-e-lint, permitindo execução paralela antes do build-e-deploy.
