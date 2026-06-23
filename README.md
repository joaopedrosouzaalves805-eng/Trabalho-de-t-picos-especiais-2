import tkinter as tk
from tkinter import filedialog, messagebox
import os
import webbrowser

arquivo_atual = None


def abrir_arquivo():
    global arquivo_atual

    caminho = filedialog.askopenfilename()

    if caminho:
        with open(caminho, "r", encoding="utf-8") as arquivo:
            area_texto.delete("1.0", tk.END)
            area_texto.insert("1.0", arquivo.read())

        arquivo_atual = caminho


def salvar_arquivo():
    global arquivo_atual

    if not arquivo_atual:
        arquivo_atual = filedialog.asksaveasfilename(
            defaultextension=".txt"
        )

    if arquivo_atual:
        with open(arquivo_atual, "w", encoding="utf-8") as arquivo:
            arquivo.write(area_texto.get("1.0", tk.END))

        messagebox.showinfo(
            "Sucesso",
            "Arquivo salvo!"
        )


def novo():
    global arquivo_atual

    arquivo_atual = None
    area_texto.delete("1.0", tk.END)


def abrir_link():
    url = entrada_url.get().strip()

    if not url:
        return

    if not url.startswith("http"):
        url = "https://" + url

    webbrowser.open(url)


janela = tk.Tk()
janela.title("Editor + Web")
janela.geometry("1000x700")

barra = tk.Frame(janela)
barra.pack(fill="x")

tk.Button(
    barra,
    text="Abrir",
    command=abrir_arquivo
).pack(side="left", padx=5)

tk.Button(
    barra,
    text="Salvar",
    command=salvar_arquivo
).pack(side="left", padx=5)

tk.Button(
    barra,
    text=" Novo",
    command=novo
).pack(side="left", padx=5)

entrada_url = tk.Entry(barra, width=50)
entrada_url.pack(side="left", padx=10)

tk.Button(
    barra,
    text=" Abrir Site",
    command=abrir_link
).pack(side="left")

area_texto = tk.Text(
    janela,
    font=("Consolas", 12)
)

area_texto.pack(
    fill="both",
    expand=True
)

janela.mainloop()
