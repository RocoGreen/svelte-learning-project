<script>
	import godot_icon from '$lib/assets/godot-icon.svg';
</script>


<aside id="streamer-view-page-right-aside">
    <header id="streamer-view-page-right-aside-header">
        <button>
            <svg width="24" height="24" viewBox="0 0 24 24" aria-hidden="true" role="presentation">
                <path d="M3 5h2v14H3V5Zm19.414 7-6.707-6.707-1.414 1.414L18.586 11H7v2h11.586l-4.293 4.293 1.414 1.414L22.414 12Z"></path>
            </svg>
        </button>
        
        <h2 id="streamer-view-page-right-aside-heading">Stream Chat</h2>

        <button>
            <svg width="24" height="24" viewBox="0 0 24 24" focusable="false" aria-hidden="true" role="presentation">
                <path fill-rule="evenodd" d="M8 2a5 5 0 0 0-1 9.9v.1a1 1 0 0 1-1 1H5a3 3 0 0 0-3 3v6h2v-6a1 1 0 0 1 1-1h1a2.99 2.99 0 0 0 2-.764A2.99 2.99 0 0 0 10 15h1a1 1 0 0 1 1 1v6h2v-6a3 3 0 0 0-3-3h-1a1 1 0 0 1-1-1v-.1A5.002 5.002 0 0 0 8 2ZM5 7a3 3 0 1 0 6 0 3 3 0 0 0-6 0Z" clip-rule="evenodd"></path>
                <path d="M22 11a4.002 4.002 0 0 1-2.956 3.862A1.5 1.5 0 0 0 20.5 16a1.5 1.5 0 0 1 1.5 1.5V22h-5v-7.126A4.002 4.002 0 0 1 18 7a4 4 0 0 1 4 4Z"></path>
            </svg>
        </button>
    </header>
    
    <hr/>

    <ul id="streamer-view-page-right-aside-chat-list">
        {#each {length : 10}}
            <li>
                <time datetime="00:00:00">00:00</time><!--

                --><span>&nbsp;</span><!--

                --><ul class="streamer-view-page-right-aside-chat-sender-badges-list">
                    {#each {length : 3}}
                        <li class="streamer-view-page-right-aside-chat-sender-badges-list-item">
                            <img class="streamer-view-page-right-aside-chat-sender-badge-icon" width="17" height="17" src={godot_icon} alt="Badge"/>
                        </li>
                    {/each}
                </ul><!--

                --><span>&nbsp;</span><!--

                --><span>Sender Name:</span><!--

                --><span>&nbsp;</span><!--

                --><span>Messageaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa</span>
            </li>
        {/each}
    </ul>

    <section id="streamer-view-page-right-aside-bottom-content">
        <div id="streamer-view-page-right-aside-bottom-top-content">
            <button id="streamer-view-page-right-aside-chat-identity-button">
                <img width="24" height="24" alt="Custom/Vanity Badge" aria-label="Custom/Vanity Badge" src="https://static-cdn.jtvnw.net/badges/v1/3158e758-3cb4-43c5-94b3-7639810451c5/2">
            </button>

            <textarea id="streamer-view-page-right-aside-send-message-input-field" placeholder="Send a message"></textarea>

            <button id="streamer-view-page-right-aside-cheer-button">
                <svg width="24" height="24" viewBox="0 0 24 24" aria-hidden="true" role="presentation">
                    <path d="M15 2h2v2h-2V2Zm5 10h2v2h-2v-2Zm0-8v2a1 1 0 0 1-1 1h-2v2h2a3 3 0 0 0 3-3V4h-2Z"></path>
                    <path fill-rule="evenodd" d="M13 9a1 1 0 0 0-1 1l7 7-14 5-3-3L7 5l3.438 3.438A2.998 2.998 0 0 1 13 7h2v2h-2Zm-5.18-.351-.725 2.03 3.762 7.106 2.572-.92-2.934-5.542L7.82 8.649Zm-2.976 8.334 1.235-3.458 2.67 5.012-2.592.926-1.313-2.48Z" clip-rule="evenodd"></path>
                </svg>
            </button>
            
            <button>
                <svg width="24" height="24" viewBox="0 0 24 24" focusable="false" aria-hidden="true" role="presentation">
                    <path d="M12 19a3 3 0 0 0 3-3H9a3 3 0 0 0 3 3Zm-6-6.5a1.5 1.5 0 1 1 3 0 1.5 1.5 0 0 1-3 0ZM16.5 11a1.5 1.5 0 1 0 0 3 1.5 1.5 0 0 0 0-3Z"></path>
                    <path fill-rule="evenodd" d="M1 12C1 5.925 5.925 1 12 1s11 4.925 11 11-4.925 11-11 11S1 18.075 1 12Zm11 9a9 9 0 1 1 0-18 9 9 0 0 1 0 18Z" clip-rule="evenodd"></path>
                </svg>
            </button>
        </div>
        
        <div id="streamer-view-page-right-aside-bottom-bottom-content">
            <div id="streamer-view-page-right-aside-bottom-bottom-left-content">
                <button>
                    <ul id="streamer-view-page-right-aside-currencies-list">
                        <li>
                            <svg width="24" height="24" viewBox="0 0 24 24">
                                <path fill-rule="evenodd" d="m12 22-9-8 9-13 9 13-9 8Zm-4.844-6.982-1.503-1.336L12 4.514l6.347 9.168-1.503 1.336L12 13l-4.844 2.018Z" clip-rule="evenodd"></path>
                            </svg>

                            <span>000</span>
                        </li>

                        <li>
                            <svg width="24" height="24" viewBox="0 0 24 24">
                                <path d="M12 5v2a5 5 0 0 1 5 5h2a7 7 0 0 0-7-7Z"></path>
                                <path fill-rule="evenodd" d="M1 12C1 5.925 5.925 1 12 1s11 4.925 11 11-4.925 11-11 11S1 18.075 1 12Zm11 9a9 9 0 1 1 0-18 9 9 0 0 1 0 18Z" clip-rule="evenodd"></path>
                            </svg>

                            <span>000</span>
                        </li>
                    </ul>
                </button>
                
                <button>
                    <svg width="24" height="24" viewBox="0 0 24 24" focusable="false" aria-hidden="true" role="presentation">
                        <path d="M13 2h-2v4h2V2Zm6 2h-2v2h2V4ZM5 4h2v2H5V4Z"></path>
                        <path fill-rule="evenodd" d="M2 22v-9l2.417-4.029A2 2 0 0 1 6.132 8h11.736a2 2 0 0 1 1.715.971L22 13v9H2Zm18-2v-5h-7v2h-2v-2H4v5h16Zm-2.132-10 1.8 3H4.332l1.8-3h11.736Z" clip-rule="evenodd"></path>
                    </svg>
                </button>
            </div>

            <div id="streamer-view-page-right-aside-bottom-bottom-right-content">
                <button>
                    <svg width="24" height="24" viewBox="0 0 24 24" focusable="false" aria-hidden="true" role="presentation">
                        <path d="M12 10a2 2 0 1 0 0 4 2 2 0 0 0 0-4Z"></path>
                        <path fill-rule="evenodd" d="M10.9 1h2.2v.228a3.362 3.362 0 0 0 5.739 2.378L19 3.444l1.556 1.555-.161.162a3.362 3.362 0 0 0 2.377 5.739H23v2.2h-.228a3.362 3.362 0 0 0-2.377 5.74l.161.16L19 20.557l-.16-.161a3.362 3.362 0 0 0-5.74 2.377V23h-2.2v-.228a3.362 3.362 0 0 0-5.74-2.377l-.16.16L3.444 19l.161-.16a3.362 3.362 0 0 0-2.377-5.74H1v-2.2h.228a3.362 3.362 0 0 0 2.377-5.739L3.445 5 5 3.444l.161.161A3.362 3.362 0 0 0 10.9 1.228V1ZM4.929 12 7 17l5 2.07L17 17l2.071-5L17 7l-5-2.071-5 2.07-2.071 5Z" clip-rule="evenodd"></path>
                    </svg>
                </button>

                <button id="streamer-view-page-right-aside-send-message-button">Chat</button>
            </div>
        </div>
    </section>
</aside>


<style>
    #streamer-view-page-right-aside {
        flex: none;
        width: 340px;
        
        display: flex;
        flex-direction: column;
    }

    #streamer-view-page-right-aside-header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        
        padding: 10px;
    }

    #streamer-view-page-right-aside-heading {
        text-align: center;
    }

    #streamer-view-page-right-aside-chat-list {
        flex: auto;
        overflow: auto;
        word-break: break-all;
        
        padding: 15px;
    }

    #streamer-view-page-right-aside-chat-list > li:not(:last-child) {
        margin-bottom: 5px;
    }

    .streamer-view-page-right-aside-chat-sender-badges-list {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        vertical-align: center;

        column-gap: 2px;
    }

    #streamer-view-page-right-aside-bottom-content {
        padding: 10px;
        padding-top: 0;
    }

    #streamer-view-page-right-aside-bottom-top-content {
        display: flex;
        align-items: center;

        padding: 5px;
        margin-bottom: 5px;

        border-color: #afafb2;
        border-width: 2px;
        border-style: solid;
        border-radius: 5px;
    }

    #streamer-view-page-right-aside-send-message-input-field {
        flex: auto;

        field-sizing: content;
        resize: none;

        width: 100%;
        max-height: 100px;
        
        border: none;
        background: none;

        margin-left: 5px;
        margin-right: 5px;
    }
    
    #streamer-view-page-right-aside-send-message-input-field:focus {
        outline: none;
    }

    #streamer-view-page-right-aside-cheer-button {
        margin-right: 5px;
    }

    #streamer-view-page-right-aside-bottom-bottom-content {
        display: flex;
    }

    #streamer-view-page-right-aside-bottom-bottom-left-content {
        display: flex;
        column-gap: 5px;
        margin-right: auto;
    }

    #streamer-view-page-right-aside-currencies-list {
        display: flex;
        column-gap: 5px;
    }

    #streamer-view-page-right-aside-currencies-list > li {
        display: flex;
        align-items: center;
        column-gap: 1px;
    }

    #streamer-view-page-right-aside-bottom-bottom-right-content {
        display: flex;
        align-items: center;
        column-gap: 5px;
    }

    #streamer-view-page-right-aside-send-message-button {
        flex: auto;
        height: 29px;
    }
</style>