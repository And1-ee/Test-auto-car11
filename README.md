# Test-auto-car11
for test auto
.method synthetic lambda$addKeyboardButtons$7$com-transmension-mobile-EnhanceActivity(Landroid/view/View;Landroid/view/MotionEvent;)Z
    .registers 6
    // 显示视频按钮点击逻辑
    invoke-virtual {p2}, Landroid/view/MotionEvent;->getAction()I
    move-result p2
    const/4 v0, 0x0
    const/4 v1, 0x1
    if-eqz p2, :cond_show
    if-eq p2, v1, :cond_hide
    goto :goto_end

    :cond_show
    invoke-virtual {p0, p1, v1}, Lcom/transmension/mobile/EnhanceActivity;->animateScale(Landroid/view/View;Z)V
    // 触发显示视频的核心逻辑（如启动MediaPlayer、显示SurfaceView）
    invoke-virtual {p0}, Lcom/transmension/mobile/EnhanceActivity;->showVideo()V
    goto :goto_end

    :cond_hide
    const/4 p2, 0x0
    invoke-virtual {p0, p1, p2}, Lcom/transmension/mobile/EnhanceActivity;->animateScale(Landroid/view/View;Z)V
    goto :goto_end

    :goto_end
    return v1
.end method

.method synthetic lambda$addKeyboardButtons$8$com-transmension-mobile-EnhanceActivity(Landroid/view/View;Landroid/view/MotionEvent;)Z
    .registers 6
    // 隐藏视频按钮点击逻辑
    invoke-virtual {p2}, Landroid/view/MotionEvent;->getAction()I
    move-result p2
    const/4 v0, 0x0
    const/4 v1, 0x1
    if-eqz p2, :cond_hide
    if-eq p2, v1, :cond_show
    goto :goto_end

    :cond_hide
    invoke-virtual {p0, p1, v1}, Lcom/transmension/mobile/EnhanceActivity;->animateScale(Landroid/view/View;Z)V
    // 触发隐藏视频的核心逻辑（如停止MediaPlayer、隐藏SurfaceView）
    invoke-virtual {p0}, Lcom/transmension/mobile/EnhanceActivity;->hideVideo()V
    goto :goto_end

    :cond_show
    const/4 p2, 0x0
    invoke-virtual {p0, p1, p2}, Lcom/transmension/mobile/EnhanceActivity;->animateScale(Landroid/view/View;Z)V
    goto :goto_end

    :goto_end
    return v1
.end method
