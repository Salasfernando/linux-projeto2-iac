<h1 align="center">Linux: servidor web Apache</h1>

<p align="center">
  <strong>Script que instala o Apache e publica um site de exemplo.</strong><br>
  Projeto de estudo de infraestrutura como código (IaC).
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Shell_Script-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Shell Script Bash">
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/Apache-2-D22128?style=for-the-badge&logo=apache&logoColor=white" alt="Apache 2">
</p>

---

## ✨ O que o script faz

| Etapa | O que faz |
|---|---|
| 1 | Atualiza os pacotes do sistema |
| 2 | Instala o Apache e o unzip |
| 3 | Baixa o site de exemplo [linux-site-dio](https://github.com/denilsonbonatti/linux-site-dio) |
| 4 | Copia os arquivos para `/var/www/html` |

---

## 🚀 Como usar

Use em um servidor ou máquina virtual com Ubuntu ou Debian.

```bash
git clone https://github.com/Salasfernando/linux-projeto2-iac.git
cd linux-projeto2-iac
sudo bash script-iac2.sh
```

Depois, abra o endereço IP da máquina no navegador.

> ⚠️ O script substitui os arquivos de mesmo nome em `/var/www/html`, inclusive o `index.html`.

---

## 👨‍💻 Autor

**Fernando Salas Ferreira**
*Desenvolvedor Full-Stack e fundador da Salas Tech*

- 🌐 Site: [salastech.com.br](https://www.salastech.com.br)
- 💼 LinkedIn: [salas-fernando](https://www.linkedin.com/in/salas-fernando/)
- 🐙 GitHub: [@Salasfernando](https://github.com/Salasfernando)

---

<p align="center">Desenvolvido com 💻 e ☕ por <strong>Salas Tech</strong>.</p>
