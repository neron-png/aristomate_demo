<script>
	import { universisFetch } from '$lib/universis_fetch';
  
	let courses = [];

	async function getGrades(){
		const result =  await universisFetch("students/me/courses")
		courses = result.value;

		console.log(courses);
		
	}

	let section = "grades";

	let tasks = [];
	let newtask;

</script>

<ion-header>
	<ion-toolbar>
		<ion-title>Universis</ion-title>
	</ion-toolbar>
	<ion-segment on:ionChange={(e) => section = e.detail.value }>
		<ion-segment-button value="grades">
			<ion-label>Grades</ion-label>
		</ion-segment-button>
		<ion-segment-button value="notes">
			<ion-label>Notes</ion-label>
		</ion-segment-button>
	</ion-segment>
</ion-header>
<ion-content>
{#if section == "grades"}
<ion-card>
	<p>Here are my grades!</p>
	<ion-button on:click={() => getGrades()}>Load my courses</ion-button>
</ion-card>
{#if courses.length == 0}
<ion-card>No courses found</ion-card>
{:else}
<ion-list>
{#each courses as c}
<ion-item>
	<ion-label>Title:{c.courseTitle}</ion-label>
	{#if c.formattedGrade}
	<ion-text>Grade:{c.formattedGrade}</ion-text>
	{:else}
	<ion-text>Not graded.</ion-text>
	{/if}
</ion-item>
{/each}
</ion-list>


{/if}
{:else if section == "notes"}
<ion-card>
	<ion-card-header>My To-Do list</ion-card-header>
		<ion-input placeholder="Add a note" label="Title" value={newtask} on:ionInput={(e)=> {newtask = e.detail.value}}>

		</ion-input>
		<ion-button on:click={() => {tasks=[...tasks, newtask]}}>
			Add
		</ion-button>
	<ion-list>

		{#each tasks as t}
		<ion-item>{t}</ion-item>
		{/each}
	</ion-list>
</ion-card>
{/if}

</ion-content> 

<ion-footer>
	<ion-toolbar>
		<ion-title>
			This is a footer!
		</ion-title>
	</ion-toolbar>
</ion-footer>
