# Resume Builder

A modular LaTeX resume built with LuaLaTeX and compiled in Visual Studio Code.

The source files are in `src/`; compiled PDFs are written to `resumes/` and temporary files to `build/`. The main resume is [`src/resumes/vitor-resume-swd.tex`](src/resumes/vitor-resume-swd.tex).

## Quick start

1. Install Git, Visual Studio Code, LuaLaTeX, and `latexmk` using the instructions for your operating system.
2. Clone and open the project:

   ```bash
   git clone https://github.com/Vitor-Curado/Resume.git
   cd Resume
   code .
   ```

3. In VS Code, install the recommended **LaTeX Workshop** extension.
4. Open `src/resumes/vitor-resume-swd.tex`, then select **View LaTeX PDF** or run **LaTeX Workshop: Build LaTeX project**.

## OS setup

### Debian-based Linux

```bash
sudo apt update
sudo apt install git texlive-latex-base texlive-latex-extra texlive-luatex texlive-fonts-recommended latexmk code
code --install-extension James-Yu.latex-workshop
```

The `code` package may require Microsoft's VS Code repository. Alternatively, install VS Code separately from [code.visualstudio.com](https://code.visualstudio.com/).

### RPM-based Linux

For Fedora:

```bash
sudo dnf install git texlive-scheme-basic texlive-latex texlive-luatex texlive-latexextra texlive-latexmk code
code --install-extension James-Yu.latex-workshop
```

Package names can vary on other RPM distributions. For openSUSE, use:

```bash
sudo zypper install git texlive-scheme-full texlive-latexmk texlive-luatex code
code --install-extension James-Yu.latex-workshop
```

### macOS

Install Homebrew if needed, then run:

```bash
brew install --cask visual-studio-code mactex-no-gui
code --install-extension James-Yu.latex-workshop
```

Open a new terminal after installing MacTeX so `lualatex` and `latexmk` are available on `PATH`.

### Windows

Install VS Code and MiKTeX with `winget`:

```powershell
winget install -e --id Microsoft.VisualStudioCode
winget install -e --id MiKTeX.MiKTeX
code --install-extension James-Yu.latex-workshop
```

Restart the terminal and VS Code after installation. Open MiKTeX Console once and enable automatic package installation.

## Manual build

From the project root, run:

```bash
latexmk -lualatex -interaction=nonstopmode -synctex=1 -outdir=resumes -auxdir=build src/resumes/vitor-resume-swd.tex
```

The resulting PDF is `resumes/vitor-resume-swd.pdf`.