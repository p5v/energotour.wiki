This API was created especially for AccommodationCatalogue.vue component, and initially, it was used in:

```app/Http/Controllers/PlaceController.php```

API Controllers stored in ```app/Http/Controllers/API/``` folder.<br>
API Routes stored in ```routes/api.php```.

```/places``` - the collection of all places<br>
```/places/{id}``` - the object of place with a specified ID

```/types``` - the collection of all types<br>
```/types/{id}``` - the collection of place id's with a specified type ID

```/categories``` - the collection of all categories<br>
```/categories/{id}``` - the collection of place id's with a specified category ID

```/properties``` - the collection of all properties<br>
```/properties/{id}``` - the collection of place id's with a specified property ID