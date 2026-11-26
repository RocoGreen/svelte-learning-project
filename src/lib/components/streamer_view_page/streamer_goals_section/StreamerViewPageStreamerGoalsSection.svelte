<script>
	import StreamerViewPageFollowersGoalSection from './followers_goal_section/StreamerViewPageFollowersGoalSection.svelte';
	import StreamerViewPageSubscribersGoalSection from './subscribers_goal_section/StreamerViewPageSubscribersGoalSection.svelte';
	
</script>


<section>
    <h2>Streamer Display Name's Goals</h2>

    <div id="streamer-view-page-streamer-goals-section-goals-container">
        <StreamerViewPageFollowersGoalSection/>

        <StreamerViewPageSubscribersGoalSection/>
    </div>
</section>


<style>
    #streamer-view-page-streamer-goals-section-goals-container {
        display: flex;
        flex-direction: column;
        row-gap: 5px;
    }
</style>