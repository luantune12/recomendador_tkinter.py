import tkinter as tk
from tkinter import ttk
from tkinter import messagebox

filmes = [
    {"titulo": "Matrix", "genero": "Ação", "ano": 1999},
    {"titulo": "John Wick", "genero": "Ação", "ano": 2014},
    {"titulo": "Velozes e Furiosos", "genero": "Ação", "ano": 2001},
    {"titulo": "Divertida Mente", "genero": "Animação", "ano": 2015},
    {"titulo": "Toy Story", "genero": "Animação", "ano": 1995},
    {"titulo": "Procurando Nemo", "genero": "Animação", "ano": 2003},
    {"titulo": "O Poderoso Chefão", "genero": "Drama", "ano": 1972},
    {"titulo": "Forrest Gump", "genero": "Drama", "ano": 1994},
    {"titulo": "A Origem", "genero": "Ficção Científica", "ano": 2010},
    {"titulo": "Interestelar", "genero": "Ficção Científica", "ano": 2014},
    {"titulo": "De Volta para o Futuro", "genero": "Ficção Científica", "ano": 1985},
    {"titulo": "Se Beber, Não Case!", "genero": "Comédia", "ano": 2009},
    {"titulo": "Superbad", "genero": "Comédia", "ano": 2007},
    {"titulo": "O Exorcista", "genero": "Terror", "ano": 1973},
    {"titulo": "Invocação do Mal", "genero": "Terror", "ano": 2013}
]


def recomendar_filmes(genero):
    filmes_recomendados = [filme for filme in filmes if filme["genero"].lower() == genero.lower()]

    if not filmes_recomendados:
        filmes_recomendados = [
            {"titulo": "Matrix", "genero": "Ação", "ano": 1999},
            {"titulo": "O Poderoso Chefão", "genero": "Drama", "ano": 1972},
            {"titulo": "A Origem", "genero": "Ficção Científica", "ano": 2010}
        ]

    return filmes_recomendados


class RecomendadorFilmesApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Sistema de Recomendação de Filmes")
        self.root.geometry("900x800")
        self.root.configure(bg="#f4f4f4")
        self.root.resizable(True, True)

        main_frame = tk.Frame(root, bg="#f4f4f4")
        main_frame.pack(expand=True, fill="both", padx=20, pady=20)

        titulo = tk.Label(
            main_frame,
            text="Sistema de Recomendação de Filmes",
            font=("Arial", 24, "bold"),
            bg="#f4f4f4",
            fg="#333333"
        )
        titulo.pack(pady=(0, 30))

        self.container = tk.Frame(
            main_frame,
            bg="white",
            padx=30,
            pady=30,
            relief="flat",
            highlightbackground="#dddddd",
            highlightthickness=1
        )
        self.container.pack(fill="both", expand=True)

        label_genero = tk.Label(
            self.container,
            text="Selecione o gênero:",
            font=("Arial", 12, "bold"),
            bg="white",
            fg="#555555",
            anchor="w"
        )
        label_genero.pack(fill="x", pady=(0, 10))

        self.generos = sorted(list(set([filme["genero"] for filme in filmes])))

        style = ttk.Style()
        style.configure("Custom.TCombobox", padding=10)

        self.combo_genero = ttk.Combobox(
            self.container,
            values=["-- Escolha um gênero --"] + self.generos,
            state="readonly",
            font=("Arial", 12)
        )
        self.combo_genero.set("-- Escolha um gênero --")
        self.combo_genero.pack(fill="x", pady=(0, 15), ipady=5)

        botoes_frame = tk.Frame(self.container, bg="white")
        botoes_frame.pack(fill="x", pady=(0, 0))

        self.btn_recomendar = tk.Button(
            botoes_frame,
            text="Recomendar Filmes",
            font=("Arial", 14),
            bg="#4CAF50",
            fg="white",
            activebackground="#45a049",
            activeforeground="white",
            relief="flat",
            cursor="hand2",
            command=self.recomendar
        )
        self.btn_recomendar.pack(side="left", fill="x", expand=True, ipady=12)

        self.btn_adicionar = tk.Button(
            botoes_frame,
            text="+",
            font=("Arial", 18, "bold"),
            bg="#2196F3",
            fg="white",
            activebackground="#1976D2",
            activeforeground="white",
            relief="flat",
            cursor="hand2",
            width=3,
            command=self.abrir_janela_adicionar
        )
        self.btn_adicionar.pack(side="left", padx=(10, 0), ipady=8)

        self.btn_recomendar.bind("<Enter>", lambda e: self.btn_recomendar.configure(bg="#45a049"))
        self.btn_recomendar.bind("<Leave>", lambda e: self.btn_recomendar.configure(bg="#4CAF50"))
        self.btn_adicionar.bind("<Enter>", lambda e: self.btn_adicionar.configure(bg="#1976D2"))
        self.btn_adicionar.bind("<Leave>", lambda e: self.btn_adicionar.configure(bg="#2196F3"))

        self.resultado_frame = tk.Frame(self.container, bg="white")
        self.resultado_frame.pack(fill="both", expand=True, pady=(20, 0))

    def abrir_janela_adicionar(self):
        janela_add = tk.Toplevel(self.root)
        janela_add.title("Adicionar Novo Filme")
        janela_add.geometry("500x400")
        janela_add.configure(bg="#f4f4f4")
        janela_add.resizable(False, False)
        janela_add.transient(self.root)
        janela_add.grab_set()

        janela_add.update_idletasks()
        x = self.root.winfo_x() + (self.root.winfo_width() // 2) - (500 // 2)
        y = self.root.winfo_y() + (self.root.winfo_height() // 2) - (400 // 2)
        janela_add.geometry(f"500x400+{x}+{y}")

        container_add = tk.Frame(
            janela_add,
            bg="white",
            padx=25,
            pady=25,
            relief="flat",
            highlightbackground="#dddddd",
            highlightthickness=1
        )
        container_add.pack(fill="both", expand=True, padx=15, pady=15)

        titulo_janela = tk.Label(
            container_add,
            text="Adicionar Novo Filme",
            font=("Arial", 16, "bold"),
            bg="white",
            fg="#333333"
        )
        titulo_janela.pack(pady=(0, 20))

        label_nome = tk.Label(
            container_add,
            text="Nome do Filme:",
            font=("Arial", 11, "bold"),
            bg="white",
            fg="#555555",
            anchor="w"
        )
        label_nome.pack(fill="x")

        entry_nome = tk.Entry(
            container_add,
            font=("Arial", 12),
            relief="solid",
            borderwidth=1
        )
        entry_nome.pack(fill="x", pady=(5, 15), ipady=5)

        label_genero_add = tk.Label(
            container_add,
            text="Gênero:",
            font=("Arial", 11, "bold"),
            bg="white",
            fg="#555555",
            anchor="w"
        )
        label_genero_add.pack(fill="x")

        combo_genero_add = ttk.Combobox(
            container_add,
            values=self.generos,
            state="readonly",
            font=("Arial", 12)
        )
        combo_genero_add.set(self.generos[0] if self.generos else "")
        combo_genero_add.pack(fill="x", pady=(5, 15), ipady=3)

        label_ano = tk.Label(
            container_add,
            text="Ano:",
            font=("Arial", 11, "bold"),
            bg="white",
            fg="#555555",
            anchor="w"
        )
        label_ano.pack(fill="x")

        entry_ano = tk.Entry(
            container_add,
            font=("Arial", 12),
            relief="solid",
            borderwidth=1
        )
        entry_ano.pack(fill="x", pady=(5, 20), ipady=5)

        def salvar_filme():
            nome = entry_nome.get().strip()
            genero = combo_genero_add.get()
            ano = entry_ano.get().strip()

            if not nome:
                messagebox.showwarning("Aviso", "Por favor, preencha o nome do filme!", parent=janela_add)
                return

            if not ano:
                messagebox.showwarning("Aviso", "Por favor, preencha o ano do filme!", parent=janela_add)
                return

            try:
                ano_int = int(ano)
                if ano_int < 1800 or ano_int > 2100:
                    messagebox.showwarning("Aviso", "Por favor, insira um ano válido!", parent=janela_add)
                    return
            except ValueError:
                messagebox.showwarning("Aviso", "O ano deve ser um número válido!", parent=janela_add)
                return

            novo_filme = {"titulo": nome, "genero": genero, "ano": ano_int}
            filmes.append(novo_filme)

            messagebox.showinfo("Sucesso", f"Filme '{nome}' adicionado com sucesso!", parent=janela_add)
            janela_add.destroy()

            genero_atual = self.combo_genero.get()
            if genero_atual != "-- Escolha um gênero --":
                self.recomendar()

        btn_salvar = tk.Button(
            container_add,
            text="Salvar Filme",
            font=("Arial", 12, "bold"),
            bg="#4CAF50",
            fg="white",
            activebackground="#45a049",
            activeforeground="white",
            relief="flat",
            cursor="hand2",
            command=salvar_filme
        )
        btn_salvar.pack(fill="x", ipady=10)

        btn_salvar.bind("<Enter>", lambda e: btn_salvar.configure(bg="#45a049"))
        btn_salvar.bind("<Leave>", lambda e: btn_salvar.configure(bg="#4CAF50"))

    def recomendar(self):
        for widget in self.resultado_frame.winfo_children():
            widget.destroy()

        genero_escolhido = self.combo_genero.get()

        if genero_escolhido == "-- Escolha um gênero --":
            aviso = tk.Label(
                self.resultado_frame,
                text="Por favor, selecione um gênero!",
                font=("Arial", 12),
                bg="white",
                fg="#e74c3c"
            )
            aviso.pack(pady=10)
            return

        genero_label = tk.Frame(self.resultado_frame, bg="#e8f5e9", padx=10, pady=10)
        genero_label.pack(fill="x", pady=(0, 15))

        tk.Label(
            genero_label,
            text="Gênero escolhido: ",
            font=("Arial", 12, "bold"),
            bg="#e8f5e9",
            fg="#333333"
        ).pack(side="left")

        tk.Label(
            genero_label,
            text=genero_escolhido,
            font=("Arial", 12),
            bg="#e8f5e9",
            fg="#333333"
        ).pack(side="left")

        titulo_resultado = tk.Label(
            self.resultado_frame,
            text="Filmes Recomendados:",
            font=("Arial", 16, "bold"),
            bg="white",
            fg="#333333",
            anchor="w"
        )
        titulo_resultado.pack(fill="x", pady=(0, 10))

        filmes_recomendados = recomendar_filmes(genero_escolhido)

        for filme in filmes_recomendados:
            filme_frame = tk.Frame(
                self.resultado_frame,
                bg="#f9f9f9",
                padx=15,
                pady=15
            )
            filme_frame.pack(fill="x", pady=(0, 10))

            borda_verde = tk.Frame(filme_frame, bg="#4CAF50", width=4)
            borda_verde.pack(side="left", fill="y")

            conteudo_frame = tk.Frame(filme_frame, bg="#f9f9f9", padx=10)
            conteudo_frame.pack(side="left", fill="both", expand=True)

            titulo_filme = tk.Label(
                conteudo_frame,
                text=filme["titulo"],
                font=("Arial", 14, "bold"),
                bg="#f9f9f9",
                fg="#333333",
                anchor="w"
            )
            titulo_filme.pack(fill="x")

            detalhes_filme = tk.Label(
                conteudo_frame,
                text=f"Gênero: {filme['genero']} | Ano: {filme['ano']}",
                font=("Arial", 11),
                bg="#f9f9f9",
                fg="#666666",
                anchor="w"
            )
            detalhes_filme.pack(fill="x")


def main():
    root = tk.Tk()
    app = RecomendadorFilmesApp(root)
    root.mainloop()


if __name__ == "__main__":
    main()