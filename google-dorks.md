# Google Dorks

## O que são Google Dorks?

Google Dorks (ou Google Hacking) são operadores avançados de pesquisa que permitem realizar buscas muito mais específicas do que uma pesquisa comum no Google.

Embora tenham sido criados para facilitar a localização de informações, esses operadores também podem revelar arquivos públicos, diretórios expostos, páginas administrativas, documentos sensíveis e outros recursos que muitas vezes foram indexados sem que seus responsáveis percebessem.

No contexto da Cybersecurity, Google Dorks são utilizados principalmente durante a fase de **Footprinting** e **OSINT (Open Source Intelligence)** para identificar informações públicas sobre um alvo sem realizar qualquer tipo de invasão.

---

# Como funciona?

Sempre que o Google visita um site, ele cria um índice contendo informações sobre páginas, documentos, imagens e diversos outros conteúdos disponíveis publicamente.

Os operadores avançados permitem filtrar esse índice utilizando critérios específicos, tornando a busca extremamente precisa.

Em outras palavras, o Google já encontrou essas informações; os Dorks apenas ajudam a localizá-las.

---

# Principais Operadores

## site:

Limita a pesquisa para um domínio específico.

Exemplo:

```
site:empresa.com
```

Retorna apenas páginas pertencentes ao domínio informado.

---

## filetype:

Busca arquivos de um determinado formato.

Exemplo:

```
site:empresa.com filetype:pdf
```

Outros formatos comuns:

- pdf
- doc
- docx
- xls
- xlsx
- ppt
- txt
- csv

---

## intitle:

Procura palavras presentes no título da página.

Exemplo:

```
intitle:"login"
```

---

## inurl:

Pesquisa termos presentes na URL.

Exemplo:

```
inurl:admin
```

---

## intext:

Procura uma palavra específica dentro do conteúdo da página.

Exemplo:

```
intext:"senha"
```

---

## cache:

Exibe a versão armazenada pelo Google.

Exemplo:

```
cache:empresa.com
```

---

## related:

Mostra sites semelhantes ao pesquisado.

Exemplo:

```
related:empresa.com
```

---

# Combinando Operadores

Os operadores podem ser utilizados juntos.

Exemplo:

```
site:empresa.com filetype:pdf
```

ou

```
site:empresa.com inurl:admin
```

ou

```
site:empresa.com intitle:"login"
```

Quanto maior a combinação, mais específica será a pesquisa.

---

# Aplicações em Cybersecurity

Durante um Pentest autorizado ou uma atividade de OSINT, Google Dorks podem auxiliar na identificação de:

- Documentos públicos
- Estrutura do domínio
- Subdiretórios indexados
- Arquivos de configuração expostos
- Páginas de login
- Painéis administrativos
- APIs documentadas
- Informações sobre colaboradores
- Vazamento acidental de documentos públicos

Essas informações ajudam a compreender melhor a superfície de ataque de uma organização.

---

# Boas práticas

Google Dorks devem ser utilizados apenas para fins educacionais, pesquisa ou avaliações autorizadas.

O simples fato de uma informação estar indexada pelo Google não significa que ela possa ser utilizada de maneira inadequada.

O objetivo do profissional de Cybersecurity é identificar riscos para que possam ser corrigidos, sempre respeitando aspectos éticos e legais.

---

# Referências

- Google Search Operators
- Google Search Central Documentation
- OWASP Testing Guide
- OSINT Framework
