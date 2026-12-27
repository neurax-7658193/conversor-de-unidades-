# conversor-de-unidades-


import tkinter as tk

# =====================================
# CONFIGURAÇÃO DA JANELA
# =====================================

janela = tk.Tk()
janela.title("Unit Converter")
janela.geometry("420x480")
janela.resizable(False, False)
janela.configure(bg="#101C2C")


# =====================================
# CORES DO PROGRAMA
# =====================================

FUNDO = "#101C2C"
PAINEL = "#1B2D44"
AZUL = "#3979B9"
BRANCO = "#FFFFFF"
CINZA = "#B8C5D6"


# =====================================
# TÍTULO
# =====================================

titulo = tk.Label(
    janela,
    text="UNIT CONVERTER",
    font=("Arial", 23, "bold"),
    bg=FUNDO,
    fg=BRANCO
)
titulo.pack(pady=(25, 5))

subtitulo = tk.Label(
    janela,
    text="Conversor de unidades",
    font=("Arial", 11),
    bg=FUNDO,
    fg=CINZA
)
subtitulo.pack(pady=(0, 25))


# =====================================
# PAINEL PRINCIPAL
# =====================================

painel = tk.Frame(
    janela,
    bg=PAINEL,
    padx=20,
    pady=20
)
painel.pack(padx=25, fill="x")


# =====================================
# CAMPO DE VALOR
# =====================================

tk.Label(
    painel,
    text="VALOR",
    font=("Arial", 10, "bold"),
    bg=PAINEL,
    fg=BRANCO
).pack(anchor="w")

entrada = tk.Entry(
    painel,
    font=("Arial", 17),
    justify="center",
    bg="#FFFFFF",
    fg="#101C2C",
    relief="flat"
)
entrada.pack(fill="x", pady=(8, 18), ipady=8)


# =====================================
# OPÇÕES DE CONVERSÃO
# =====================================

opcoes = {
    "Metros → Quilômetros": 0.001,
    "Quilômetros → Metros": 1000,
    "Centímetros → Metros": 0.01,
    "Metros → Centímetros": 100,
    "Quilogramas → Gramas": 1000,
    "Gramas → Quilogramas": 0.001
}

tk.Label(
    painel,
    text="CONVERSÃO",
    font=("Arial", 10, "bold"),
    bg=PAINEL,
    fg=BRANCO
).pack(anchor="w")

selecao = tk.StringVar(value="Metros → Quilômetros")

menu = tk.OptionMenu(
    painel,
    selecao,
    *opcoes.keys()
)
menu.config(
    font=("Arial", 11),
    bg="#FFFFFF",
    fg="#101C2C",
    relief="flat",
    highlightthickness=0
)
menu.pack(fill="x", pady=(8, 20), ipady=5)


# =====================================
# FUNÇÃO DE CONVERSÃO
# =====================================

def converter():

    try:
        valor = float(entrada.get().replace(",", ""))

        fator = opcoes[selecao.get()]

        resposta = valor * fator

        resultado.config(
            text=f"{resposta:g}",
            fg="#75C5FF"
        )

    except ValueError:
        resultado.config(
            text="Digite um número válido!",
            fg="#FF7777"
        )


# =====================================
# BOTÃO
# =====================================

botao = tk.Button(
    painel,
    text="CONVERTER",
    font=("Arial", 12, "bold"),
    bg=AZUL,
    fg=BRANCO,
    activebackground="#5596D4",
    activeforeground=BRANCO,
    relief="flat",
    command=converter,
    cursor="hand2"
)
botao.pack(fill="x", ipady=10)


# =====================================
# RESULTADO
# =====================================

tk.Label(
    janela,
    text="RESULTADO",
    font=("Arial", 10, "bold"),
    bg=FUNDO,
    fg=CINZA
).pack(pady=(25, 5))

resultado = tk.Label(
    janela,
    text="0",
    font=("Arial", 25, "bold"),
    bg=FUNDO,
    fg=BRANCO
)
resultado.pack()


# =====================================
# INICIAR INTERFACE
# =====================================

janela.mainloop()
