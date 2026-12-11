# CI/CD

[← Volver al README](../README.md)

Los dos repositorios del proyecto (web e infraestructura) usan GitHub Actions con dos workflows: **controles de seguridad** en cada PR y **versionado automático** en cada merge a `main`. Los workflows de la infraestructura se pueden ver en [lumori-templates-public](https://github.com/jlbm1999/lumori-templates-public/tree/main/.github/workflows).

## Flujo de trabajo

```mermaid
gitGraph
    commit id: "base"
    branch feature
    checkout feature
    commit id: "cambio"
    commit id: "fix"
    checkout main
    merge feature id: "PR merge" tag: "v0.0.2"
    branch feature-2
    checkout feature-2
    commit id: "nueva función [minor]"
    checkout main
    merge feature-2 tag: "v0.1.0"
```

```mermaid
flowchart LR
    PR["Pull request → main"] --> SC
    subgraph SC["Security checks (en paralelo)"]
        direction TB
        G["gitleaks<br/>secretos en el historial"]
        CL["cfn-lint<br/>plantillas CFN"]
        CK["Checkov<br/>seguridad IaC"]
        BD["Bandit<br/>Python"]
        SH["ShellCheck<br/>Bash"]
    end
    SC -- "todo OK" --> M["Merge a main"]
    M --> T["Auto-tag"]
    T --> R["GitHub Release vX.Y.Z"]
```

En el repositorio de la web solo se ejecuta el escaneo de secretos; el resto de herramientas son específicas de la infraestructura.

## Versionado semántico automático

Cada push a `main` crea un tag anotado y una GitHub Release. El tipo de incremento se decide por el mensaje del último commit:

```mermaid
flowchart LR
    MSG["Mensaje del commit"] --> Q1{"¿contiene [major]?"}
    Q1 -- "sí" --> MA["vX+1.0.0"]
    Q1 -- "no" --> Q2{"¿contiene [minor]?"}
    Q2 -- "sí" --> MI["vX.Y+1.0"]
    Q2 -- "no" --> PA["vX.Y.Z+1 (patch)"]
    MA & MI & PA --> TAG["git tag -a + push"] --> REL["gh release create"]
```

- Si no hay ningún tag previo, se parte de `v0.0.0`.
- Los permisos del token se limitan a lo justo: `contents: read` para los análisis y `contents: write` solo para el job que crea tags.
