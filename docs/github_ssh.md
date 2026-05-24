# GitHub i SSH

Repozytorium można wysyłać na GitHub przez adres SSH w formacie:

```bash
git@github.com:USER/REPO.git
```

Przed użyciem SSH należy mieć dodany klucz publiczny do konta GitHub i sprawdzić połączenie poleceniem:

```bash
ssh -T git@github.com
```

SSH (Secure Shell) to protokół szyfrowanego połączenia, który pozwala bezpiecznie wysyłać kod na GitHub bez wpisywania hasła przy każdym push. Zamiast hasła używa pary kluczy: prywatnego (na komputerze) i publicznego (dodanego do konta GitHub). Warto używać SSH, bo jest bezpieczniejsze od HTTPS z hasłem i wygodniejsze przy codziennej pracy z repozytorium.
