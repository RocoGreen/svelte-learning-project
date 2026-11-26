<script>
	import StreamerViewPageStreamerGoalsSection from './../../lib/components/streamer_view_page/streamer_goals_section/StreamerViewPageStreamerGoalsSection.svelte';
	import StreamerViewPageAboutStreamerSection from './../../lib/components/streamer_view_page/about_streamer_section/StreamerViewPageAboutStreamerSection.svelte';
    import test_video from '$lib/assets/test_video.mp4';
    import StreamerViewPageHeader from '$lib/components/streamer_view_page/header/StreamerViewPageHeader.svelte';
</script>


<main>
    <div>
        <video src={test_video} autoplay loop controls></video>

        <div id="streamer-view-page-below-video-content">
            <StreamerViewPageHeader/>

            <div id="streamer-view-page-below-header-content">
                <StreamerViewPageAboutStreamerSection/>

                <StreamerViewPageStreamerGoalsSection/>
            </div>
        </div>
    </div>
</main>


<style>
    main {
        overflow: auto;

        display: flex;

        background-color: #f7f7f8;

    }

    video {
        width: 100%;
    }

    #streamer-view-page-below-video-content {
        display: flex;
        flex-direction: column;
        row-gap: 15px;
        padding: 10px;
    }

    #streamer-view-page-below-header-content {
        display: flex;
        column-gap: 20px;
    }
</style>