# EEL580 — Arquitetura de Computadores (Turma 2026.2)

Repositório agregador dos trabalhos práticos da disciplina **EEL580 — Arquitetura de Computadores** da **Escola Politécnica da Universidade Federal do Rio de Janeiro (UFRJ)**, organizados em submódulos Git independentes.

- **Professor:** Diego Leonel Cadete Dutra
- **Integrantes:**
  - Jeson Wen Chen — DRE: `123051893`
  - João Batista Alves Brasil Junior — DRE: `121091172`
  - Paulo Cesar Vaz de Barros — DRE: `123105464`

---

## Submódulos e Entregas

| Submódulo / Projeto | Descrição | Repositório | Relatório Final (PDF) |
| :--- | :--- | :--- | :--- |
| **DGEMM** | Otimizações progressivas (*Going Faster*: Python, C, AVX2, Unroll+FMA, Cache Blocking, OpenMP), bibliotecas (oneMKL, PyTorch CPU/GPU FP64) e estudo paramétrico | [juniorcomp/DGEMM](https://github.com/juniorcomp/DGEMM) | [DGEMM.pdf](https://github.com/juniorcomp/DGEMM/blob/main/Relatorio/DGEMM.pdf) |
| **Somador Vetorial (AVX)** | Somador/subtrator combinacional CLA de 32 bits em VHDL (elementos de 4, 8, 16 e 32 bits), validado em 35/35 vetores no GHDL 6.0.0 | [juniorcomp/RISC-V](https://github.com/juniorcomp/RISC-V/tree/main/Somador_Vetorial_VHDL) | [Somador Vetorial.pdf](https://github.com/juniorcomp/RISC-V/blob/main/Somador_Vetorial_VHDL/Relatorio/Somador%20Vetorial.pdf) |
| **CPU RISC-V Básica** | Pipeline RV32I de 5 estágios (21 instruções) em VHDL + Digital, com *forwarding*, *bypass* WB→ID, *load-use stall*, *flush*, `Load Enable` com mux assíncrono de RAM e portas `carry`/`overflow` | [juniorcomp/RISC-V](https://github.com/juniorcomp/RISC-V/tree/main/Trabalho_RiscV_Digital_Basic) | [RiscVBásico.pdf](https://github.com/juniorcomp/RISC-V/blob/main/Trabalho_RiscV_Digital_Basic/Relatorio/RiscVB%C3%A1sico.pdf) |
| **CPU RISC-V Vetorial (SIMD)** | Extensão SIMD ($32 \times 128$ bits, 4 lanes de 32 bits, 8 instruções em `custom-0`/`custom-1`), `vector_assembler.py`, isolamento de *carry*/*overflow* e speedup real de $3{,}40\times$ no GHDL | [juniorcomp/RISC-V](https://github.com/juniorcomp/RISC-V/tree/main/Trabalho_RiscV_Digital_SIMD) | [RiscVVetorial.pdf](https://github.com/juniorcomp/RISC-V/blob/main/Trabalho_RiscV_Digital_SIMD/Relatorio/RiscVVetorial.pdf) |

---

## Como Clonar com Todos os Submódulos

```bash
git clone --recursive https://github.com/juniorcomp/arqcomp_26_2.git
```

Caso já tenha clonado o repositório sem `--recursive`, inicialize os submódulos com:

```bash
git submodule update --init --recursive
```

## Referência Base da Disciplina
- PATTERSON, D. A.; HENNESSY, J. L. *Computer Organization and Design RISC-V Edition: The Hardware Software Interface*. 2. ed. Cambridge, MA: Morgan Kaufmann (Elsevier), 2021. ISBN `978-0-12-820331-6`.
