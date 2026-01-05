# 1_phyton.my
# =====================================
# TREINO PYTHON — DO ZERO AO INTERMEDIÁRIO
# =====================================


# oiii to comentando uma linhaaaa

print("INÍCIO DO TREINO")
print("-----------------\n")

# ===============================
# NÍVEL 1 — VARIÁVEIS E CONTAS
# ===============================
print("NÍVEL 1 — VARIÁVEIS")

alunos = 120
valor_por_aluno = 40

total = alunos * valor_por_aluno 

print("Alunos:", alunos)
print("Valor por aluno:", valor_por_aluno)
print("Total:", total)

# EXERCÍCIO:
# - Mude o número de alunos
# - Mude o valor
# - Veja o total mudar

print("\n")

# ===============================
# NÍVEL 2 — DECISÃO (IF / ELSE)
# ===============================
print("NÍVEL 2 — DECISÃO")

if total < 3000:
    print("Faturamento baixo")
else:
    print("Faturamento alto")

# EXERCÍCIO:
# - Mude os valores acima
# - Faça cair no outro caso

print("\n")

# ===============================
# NÍVEL 3 — LISTAS (VÁRIOS DADOS)
# ===============================
print("NÍVEL 3 — LISTAS")

empresas = ["Alfa", "Beta", "Gama", "Omega"]
alunos_empresa = [120, 80, 300, 240]

print("Empresas:", empresas)
print("Alunos:", alunos_empresa)

# EXERCÍCIO:
# - Adicione uma nova empresa
# - Adicione o número de alunos dela

print("\n")

# ===============================
# NÍVEL 4 — REPETIÇÃO (FOR)
# ===============================
print("NÍVEL 4 — REPETIÇÃO")

for i in range(len(empresas)):
    faturamento = alunos_empresa[i] * valor_por_aluno
    print(empresas[i], "faturou", faturamento)

# EXERCÍCIO:
# - Mude o valor por aluno
# - Veja todas mudarem juntas

print("\n")

# ===============================
# NÍVEL 5 — DADOS ORGANIZADOS
# ===============================
print("NÍVEL 5 — DICIONÁRIO")

empresas = [ 
    {
    "nome": "Alfa",
    "alunos": 120,
    "valor": 35
         },
    {
    "nome": "Beta",
    "alunos": 80,
    "valor": 40, 
         },
]

for empresa in empresas:
    total_empresa = empresa["alunos"] * empresa["valor"]
    print("Empresa:", empresa["nome"])
    print("Total:", total_empresa)
    print("---")


# EXERCÍCIO:
# - Mude alunos
# - Mude valor
# - Veja o impacto

print("\n")

# ===============================
# NÍVEL 6 — MINI RESUMO FINAL
# ===============================
print("NÍVEL 6 — RESUMO")

empresas = [
    {"nome": "Alfa", "alunos": 120, "valor": 35},
    {"nome": "Beta", "alunos": 80, "valor": 40},
    {"nome": "Gama", "alunos": 300, "valor": 30}
]

total_geral = 0

for e in empresas:
    total = e["alunos"] * e["valor"]
    total_geral += total
    print(e["nome"], "->", total)

print("TOTAL GERAL:", total_geral)

if total < 5000:
    print ("faturamento baixo")
elif total < 10000:
        print ("faturamento mediano")
else:
    print ("faturamento alto")

print("\nFIM DO TREINO")
