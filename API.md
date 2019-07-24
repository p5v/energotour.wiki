This API was created especially for AccommodationCatalogue Vue JS component.

```/places``` - the route where this component is used

API Controllers stored in ```app/Http/Controllers/API/``` folder.<br>
API Routes stored in ```routes/api.php```.

```/api/places``` - the collection of all places<br>
```/api/places/{id}``` - the object of place with a specified ID

```/api/types``` - the collection of all types<br>
```/api/types/{id}``` - the collection of place id's with a specified type ID

```/api/categories``` - the collection of all categories<br>
```/api/categories/{id}``` - the collection of place id's with a specified category ID

```/api/properties``` - the collection of all properties<br>
```/api/properties/{id}``` - the collection of place id's with a specified property ID

```/api/min-price/{id}``` - the minimal price for the specified place ID

```/api/max-discount/{id}``` - the maximal discount for the specified place ID