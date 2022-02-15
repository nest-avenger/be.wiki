**Cara install**

```bash
npm i -g @nestjs/cli
```

Ini akan melakukan install pada global, artinya diinstallkan pada sistem komputer kita dan bisa diakses kapan saja dan dari folder mana saja.

**Membuat Project**

```bash
nest new <nama_project>
```

**File default yang telah di generate**

- `app.controller.ts` merupakan file yang digunakan sebagai control dasar dengan 1 rute
- `app.module.ts` merupakan file yang bertugas sebagai modul root aplikasi
- `app.servvice.ts` merupakan file yang akan digunakan sebagai penyedia layanan dasar pada 1 metode
- `main.ts` merupakan file yang digunakan nest sebagai core untuk membuat instance aplikasi Nest

**Cara menjalankan project**

```bash
npm run start
```

---

**Controller**

Controller ini bertanggung jawab untuk menerima permintaan atau request. Ini erat kaitannya dengan perutean. Sehingga dalam sebuah kontrol terdiri dari beberapa rute yang saling bertugas masing masing.

Jangan lupa tambahkan pada Module

`controllers: [NamaController]`

**Cara membuat controller manual**

```tsx
import {Controller, Get} from "@nestjs/common"

@Controller("users")
export class UsersCotroller {
  @Get('/')
  findAll(): User[] {
		return [{name: "Asrul"}, {name: "Anis"}];
	}
}
```

Catatan:

Response yang diberikan akan jika berupa object atau array akan dilakukan serialize ke JSON oleh nest, tapi jika hanya mengirimkan nilai berupa nilai primitif javascript maka akan dikembalikan sebagai nilai itu sendiri. 

Response bisa di inject dengan `findAll(@Res() response)` sehingga bisa di ubah dengan `response.status(200).send("Apa Kabar")`

`HttpStatus`

**Status Code**

```tsx
@Post()
@HttpCode(204)
create() {
  return 'This action adds a new cat';
}
```

**Response**

```tsx
@Get()
  findAll(@Res() response): string {
    return response.status(200).send("OK");
}
```

**Request**

```tsx
@Get()
  findAll(@Req() request: Request): string {
    return 'This action returns all cats';
}
```

**Param**

```tsx
@Get(':id')
findOne(@Param('id') id: string): string {
  return `This action returns a #${id} cat`;
}
```

**Body**

```tsx
@Post()
async create(@Body() createCatDto: CreateCatDto) {
  return 'This action adds a new cat';
}
```

**Query**

```tsx
@Get()
findAll(@Query() query: ListAllEntities) {
  return `This action returns all cats (limit: ${query.limit} items)`;
}
```

Headers

```tsx
@Post()
@Header('Cache-Control', 'none')
create() {
  return 'This action adds a new cat';
}
```

**Redirect**

```tsx
@Get()
@Redirect('https://nestjs.com', 301)
```

**Cara generate controller**

```bash
nest g co <nama-controller> --no-spec
```