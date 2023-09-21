# Analyseren

Als eerste heb ik de documentatie van SvelteKit erbij gepakt. Hoe installeer ik op de juiste wijze en hoe richt ik deze correct in?
Voor het goed installeren gebruikte ik de volgende commando's `npm create svelte@latest` vervolgens installeerde ik node `npm init` `npm install` en tot slot de slice-machine van prismic: `npx @slicemachine/init@latest`

# Ontwerpen

Voor het ontwerpen had ik eerst nog wat schetsen gemaakt. 

![Schermafbeelding 2023-09-21 om 19 32 51](https://github.com/Stefan-Espant/your-tribe-for-life-profile-card/assets/89298385/902e8a25-1319-450b-992f-15003054ed4f)

Ook had ik een nieuwe manier van schetsen toegepast: het datamodel. Het datamodel geeft duidelijk weer welke elementen er in moeten komen en dat de pagina sowieso een `unique identity` nodig heeft.

![Schermafbeelding 2023-09-21 om 19 30 08](https://github.com/Stefan-Espant/your-tribe-for-life-profile-card/assets/89298385/464bc73f-759a-4115-a6dc-e87908b4540b)

# Bouwen
Als eerst ontdekte ik dat in prismic afbeeldingen een `width` en `height` meegegeven kon worden. Die endpoints kon ik meegeven aan een afbeelding in een attribuut. 

<img width="805" alt="Schermafbeelding 2023-09-15 om 14 57 05" src="https://github.com/Stefan-Espant/your-tribe-for-life-profile-card/assets/89298385/21d3fb3a-830a-49c3-8bff-aa449dae7ab4">

In de html:
```html
<div data-slice-type={slice.slice_type} data-slice-variation={slice.variation}>
	<img src={slice.primary.mainimage.url} alt={slice.primary.mainimage.alt} width={slice.primary.mainimage.dimensions.width} height={slice.primary.mainimage.dimensions.height} />
</div>
```

## De slice-structuur

Om mijn visitekaartje had ik vier slices aangemaakt: een GithubHandle, een titel, afbeelding en een korte paragraaf:

![Schermafbeelding 2023-09-21 om 17 17 32](https://github.com/Stefan-Espant/your-tribe-for-life-profile-card/assets/89298385/58cfae2b-2c97-4039-a163-2995968e8a6d)



# Integreren

Voor het deployen heb ik gebruik gemaakt van Vercel. 
Daarop 

# Testen
Voor het testen heb ik eerst `Pagespeed Insights` gebruikt.

<img width="1440" alt="Schermafbeelding 2023-09-14 om 11 33 46" src="https://github.com/Stefan-Espant/your-tribe-for-life-profile-card/assets/89298385/1cba6d4f-99a9-4403-8979-4fbb826a5be9">

<img width="1440" alt="Schermafbeelding 2023-09-14 om 11 33 50" src="https://github.com/Stefan-Espant/your-tribe-for-life-profile-card/assets/89298385/58375b15-7184-4716-b3b0-1c29b2364fe7">

[Pagespeed Insights resultaat](https://pagespeed.web.dev/analysis/https-svelte-visitekaartje-stefan-vercel-app/bkknrw05bt?form_factor=mobile )