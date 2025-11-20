```javascript
const compteur = document.querySelector("#compteur") as Element
let i = 0

const increment = (e: Event) => {
    i++
    const span = compteur?.querySelector("span")
    if ( span ) {
        span.innerText = i.toString()
    }
}

compteur?.addEventListener("click", increment)

type ArrStrNum = (string | number)[]

const newArr: ArrStrNum = ["Banane", 2]

type ObjectMixte = { [key: string]: string | number }

const User: ObjectMixte = { firstname: "John", lastname: "Doe", zipCode: 22400 }

type DateString = string

const maDate: DateString = "25/12/2025"

const maDate2: DateString = "2025-12-25"

function toto<ArgType>(arg: ArgType): ArgType {
	return arg
}

let titi = toto(3)

let tita = toto(true)

let tutu = toto<string>("Bonjour !")



const compteur = document.querySelector<HTMLButtonElement>("#compteur")




function first<Type>(arg: Type[]): Type {
    return arg[0]
}

const firstIndex: Array<string | number> = ["Banane", "Pomme", 1]

type Genial<ArgType> = (arg: ArgType) => ArgType

const afficherNombre:Genial<number> = (arg) => arg

console.log(afficherNombre(2))

function consoleSize<Type extends { length: number }>(arg: Type): Type {
    console.log(arg.length)
    return arg
}

const tab = consoleSize(["Banane", "Poire"])

type User = { firstname: string, lastname: string }

type UserKey = keyof User

function getUserProp(user: User, key: UserKey) {
  return user[key];
}

const u: User = { firstname: "John", lastname: "Doe" };

// console.log(getUserProp(u, "firstname")); // OK
// console.log(getUserProp(u, "lastname"));  // OK

type Username = User['firstname']


function setFirstname(user: User, firstname: Username): User {
  return { ...user, firstname };
}

console.log(setFirstname(u, "Alice"));
```