STEP 1 - Model one object


{

"id" : 5,

 "name": "Roguelike"

 }


STEP 2 - Nest an object


"id": 12,

 "title": "Hades", 

"releaseYear": 2020,

 "rating": 9.3, 

"genre": {

"id": null 

"name": null}

 }


STEP 3 - Build a list

[ 

{"id": 13,
"title": "Zeus",
"releaseYear": 2021,
"rating": 8.3,
"genre": {
"id": null
"name": null

}

,{

"id": 12,
"title": "Hades",
"releaseYear": 2020,
"rating": 9.3,
"genre": {
"id": null
"name": null

    } 

}

]



STEP 4 - Fix the broken JSON

{ 'title': 'Celeste' }

// need double qoutes for string "title": "celeste"


{ "id": 3, "rating": 9.1, }

//the xtra comma after the rating ({"rating": 9.1})


{ title: "Hades", "releaseYear": 2020 }

// titlte needs double quotes ({"title"})


{ "rating": "9.3" } (the field it fills is a double)

// 9.3 doesnt need quotes because JSON doesnt distinguish whole numbers from decimals ( {"rating": 9.3 })
